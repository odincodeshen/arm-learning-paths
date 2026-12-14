---
title: Build and inspect the AArch64 speed application
weight: 3
layout: learningpathall
draft: true
---

## Save the application source

Open a Bash shell on the **Linux host** running FVP. Create a temporary build directory.

```sh
build_dir=$(mktemp -d /tmp/zena-speedack-build.XXXXXX)
cd "$build_dir"
printf 'Build directory: %s\n' "$build_dir"
```

`mktemp` replaces the six `X` characters with a unique suffix. Keep the printed path for deployment and redeployment after the reboot. Paste the following source into `speed-ack.c` in that directory.

The program has two modes, `receive` and `send`. The sender writes three newline-delimited speed values and closes its write side. The receiver checks the exact sequence, logs the values, replies with one application-level ACK, and exits. Run a new receiver for each test.

```c
#include <arpa/inet.h>
#include <errno.h>
#include <signal.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

static const char speeds[] = "0\n42\n63\n";
static const char ack[] = "ACK samples=3\n";

static int send_text(int fd, const char *text)
{
    size_t length = strlen(text);
    while (length > 0) {
        ssize_t sent = write(fd, text, length);
        if (sent < 0 && errno == EINTR)
            continue;
        if (sent <= 0)
            return -1;
        text += sent;
        length -= (size_t)sent;
    }
    return 0;
}

static int expect_text(int fd, const char *expected)
{
    char received[64];
    size_t length = strlen(expected);
    size_t used = 0;
    while (used < length + 1) {
        ssize_t count = read(fd, received + used, length + 1 - used);
        if (count < 0 && errno == EINTR)
            continue;
        if (count < 0)
            return -1;
        if (count == 0)
            return used == length && memcmp(received, expected, length) == 0 ? 0 : -1;
        used += (size_t)count;
    }
    return -1;
}

static int receive_speeds(int listener, const struct sockaddr_in *address)
{
    int reuse = 1;
    if (setsockopt(listener, SOL_SOCKET, SO_REUSEADDR, &reuse, sizeof(reuse)) < 0 ||
        bind(listener, (const struct sockaddr *)address, sizeof(*address)) < 0 ||
        listen(listener, 1) < 0) {
        perror("listener");
        return EXIT_FAILURE;
    }
    puts("READY");
    fflush(stdout);

    int peer = accept(listener, NULL, NULL);
    if (peer < 0) {
        perror("accept");
        return EXIT_FAILURE;
    }

    int status = EXIT_FAILURE;
    if (expect_text(peer, speeds) == 0) {
        puts("Dashboard: speed = 0 km/h");
        puts("Dashboard: speed = 42 km/h");
        puts("Dashboard: speed = 63 km/h");
        fflush(stdout);
        if (send_text(peer, ack) == 0)
            status = EXIT_SUCCESS;
        else
            perror("send ACK");
    } else {
        fputs("Unexpected speed data\n", stderr);
    }
    close(peer);
    return status;
}

static int send_speeds(int peer, const struct sockaddr_in *address)
{
    if (connect(peer, (const struct sockaddr *)address, sizeof(*address)) < 0 ||
        send_text(peer, speeds) < 0 || shutdown(peer, SHUT_WR) < 0) {
        perror("speed transfer");
        return EXIT_FAILURE;
    }
    if (expect_text(peer, ack) != 0) {
        fputs("Missing or unexpected ACK\n", stderr);
        return EXIT_FAILURE;
    }
    fputs(ack, stdout);
    return EXIT_SUCCESS;
}

int main(int argc, char **argv)
{
    if (argc != 4 || (strcmp(argv[1], "receive") != 0 && strcmp(argv[1], "send") != 0)) {
        fprintf(stderr, "Usage: %s receive|send IPV4 PORT\n", argv[0]);
        return EXIT_FAILURE;
    }

    char *end;
    long port = strtol(argv[3], &end, 10);
    struct sockaddr_in address = { .sin_family = AF_INET };
    if (end == argv[3] || *end != '\0' || port < 1 || port > UINT16_MAX ||
        inet_pton(AF_INET, argv[2], &address.sin_addr) != 1) {
        fputs("Expected a numeric IPv4 address and port 1–65535\n", stderr);
        return EXIT_FAILURE;
    }
    address.sin_port = htons((uint16_t)port);
    signal(SIGPIPE, SIG_IGN);

    int fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) {
        perror("socket");
        return EXIT_FAILURE;
    }
    int status = strcmp(argv[1], "receive") == 0
        ? receive_speeds(fd, &address) : send_speeds(fd, &address);
    close(fd);
    return status;
}
```

## Compile and inspect the binary

Run this block from the directory containing `speed-ack.c` on the **Linux build host**. The native command passed on DGX Spark. Static linking keeps the sample from depending on a guest's dynamic loader or shared libraries.

```sh
cc --version | sed -n '1p'
cc -std=c11 -O2 -Wall -Wextra -Werror -static speed-ack.c -o speed-ack
file speed-ack
readelf -h speed-ack
readelf -l speed-ack
sha256sum speed-ack > speed-ack.sha256
cat speed-ack.sha256
```

Check `Machine: AArch64` in the ELF header and confirm that the program headers have no `INTERP` entry. For your actual ISV application, record your supported compiler or target SDK, sysroot, loader, and required libraries. If the application uses shared libraries, inspect the ELF interpreter with `readelf -l` and required libraries with `readelf -d`. Build against a sysroot matching the intended guest release. [Yocto Project SDK overview](https://docs.yoctoproject.org/sdk-manual/intro.html)

The manual DGX build used GCC 15.2.0. The following lines from `file`, `readelf -h`, and `cat speed-ack.sha256` show the architecture, linking mode, and checksum of that build.

```output
speed-ack: ELF 64-bit LSB executable, ARM aarch64, version 1 (GNU/Linux), statically linked, BuildID[sha1]=c943ccac8544f0d82acef94b4483b6584b7ea660, for GNU/Linux 3.7.0, not stripped
  Machine:                           AArch64
fe3ea5c1d8afdb8b69dd1c9f45e744e43f0953b3f46b6ecac8a5b5b8bd7008f9  speed-ack
```

Use the checksum generated by your own build in the deployment step. Keep `speed-ack` and `speed-ack.sha256` together.

**VERFITY — x86-64 cross-build.** With an `aarch64-linux-gnu-gcc` cross-toolchain and its target static C library, substitute that executable for `cc` and repeat the ELF checks. The operator supplied the native DGX build output. The x86-64 cross-build result remains open.
<!-- VERIFY: Build on x86-64 and check the resulting AArch64 ELF. -->

Continue to [deploy the application](3_deploy_to_guests.md) from the same host shell.
