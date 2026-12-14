---
title: Copy the binary to both Xen guests
weight: 4
layout: learningpathall
draft: true
---

## Prepare guest SSH access

Run this lab on your own CFG2 FVP instance with private copies of its writable images. Keep the forwarded Dom0 SSH port local to your build host. Deploy through each guest's management interface (`eth0` on the reference image). The speed exchange will use a separate VLAN 200 interface.

Use the SSH accounts and keys authorized for your lab. On the **Linux build host**, create a fresh SSH workspace. `mktemp -d` prints the path it created, and `lab=$(mktemp -d)` saves that path in the shell variable `lab`.

```sh
lab=$(mktemp -d)
printf 'SSH workspace: %s\n' "$lab"
ssh-keygen -q -t ed25519 -N '' -f "$lab/lab_ed25519"
cat "$lab/lab_ed25519.pub"
```

Use `"$lab"` in the commands that follow. If you open another Bash shell on the same host, run `printf 'lab=%q\n' "$lab"` in the original shell and paste the printed assignment into the new one. This gives both shells the path to the same key and SSH configuration.

From Dom0, open each guest with `xl console -e '^g' domu1` or `xl console -e '^g' domu2`. In each guest, confirm the hostname, record the IPv4 address of `eth0`, and check the SSH socket or service:

```sh
hostname
ip -4 -o addr show dev eth0 scope global
systemctl is-active sshd.socket || systemctl is-active sshd.service
```

The manual DGX run reported the following results.

| Guest hostname | Management IPv4 on `eth0` | SSH socket or service check |
|---|---|---|
| `domu1` | `172.20.51.2/24` | `active` |
| `domu2` | `172.20.51.3/24` | `active` |

The addresses were assigned dynamically. Use the values from your own run and omit the `/24` prefix length in the SSH configuration below. The deployment step verifies an SSH connection through Dom0.

Authorize the temporary **public** key for your lab account in each guest, then press **Ctrl+g** to return to Dom0. In the `printf` line, replace `PASTE_THE_FULL_PUBLIC_KEY_LINE` with the complete line from `cat "$lab/lab_ed25519.pub"`, including `ssh-ed25519`. Keep the single quotes around the line.

```sh
mkdir -p "$HOME/.ssh" && chmod 700 "$HOME/.ssh"
printf '%s\n' 'PASTE_THE_FULL_PUBLIC_KEY_LINE' >> "$HOME/.ssh/authorized_keys"
chmod 600 "$HOME/.ssh/authorized_keys"
```

## Copy the application through Dom0

Back on the **Linux build host**, set up an SSH jump through Dom0. Replace `2222` with your actual Dom0 SSH forwarding port and both IP placeholders with the guest `eth0` addresses. Keep this shell open so it retains the `lab` variable. The private DGX lab image uses `root` and the Dom0 hop accepts SSH's `none` authentication. Use your lab's configured authentication and account if they differ. The example uses a temporary known-hosts file to keep this disposable FVP's host keys separate from other instances.

```sh
dom0_port=2222
domu1_mgmt='DOMU1_MANAGEMENT_IP'
domu2_mgmt='DOMU2_MANAGEMENT_IP'

cat > "$lab/ssh_config" <<EOF
Host zena-lab-dom0
    HostName 127.0.0.1
    Port $dom0_port
    User root
    PreferredAuthentications none

Host zena-lab-domu1
    HostName $domu1_mgmt

Host zena-lab-domu2
    HostName $domu2_mgmt

Host zena-lab-domu1 zena-lab-domu2
    User root
    ProxyJump zena-lab-dom0
    PreferredAuthentications publickey
    IdentityFile "$lab/lab_ed25519"
    IdentitiesOnly yes

Host *
    BatchMode yes
    ConnectTimeout 12
    StrictHostKeyChecking accept-new
    UserKnownHostsFile "$lab/known_hosts"
EOF
```

Change to the directory that contains the `speed-ack` and `speed-ack.sha256` files from the [build step](2_build_speed_app.md). In the same Bash shell, use `cd "$build_dir"`. If you opened another shell, set `build_dir` to the path printed after `Build directory:` first. `scp` reads the files from the current directory. The SSH workspace in `$lab` holds the key and connection settings.

Verify the Dom0 and guest identities before copying any files. The manual DGX session reported `fvp-rd-aspen` for Dom0, then `domu1` and `domu2` with `aarch64` in each guest.

```sh
ssh -F "$lab/ssh_config" zena-lab-dom0 'hostname && xl list' &&
ssh -F "$lab/ssh_config" zena-lab-domu1 'hostname && uname -m' &&
ssh -F "$lab/ssh_config" zena-lab-domu2 'hostname && uname -m'
```

From the build directory, check the local file, then deploy and verify it in each guest.

```sh
(
    set -e
    sha256sum -c speed-ack.sha256

    for target in zena-lab-domu1 zena-lab-domu2; do
        printf '\n=== %s ===\n' "$target"
        ssh -F "$lab/ssh_config" "$target" 'mkdir -p "$HOME/zena-speed-ack"'
        scp -F "$lab/ssh_config" speed-ack speed-ack.sha256 "$target:zena-speed-ack/"
        ssh -F "$lab/ssh_config" "$target" \
            'cd "$HOME/zena-speed-ack" && sha256sum -c speed-ack.sha256 && chmod u+x speed-ack && test -x speed-ack && pwd'
    done
)
```

The parentheses run the block in a subshell. `set -e` stops that block if a command fails. The first `sha256sum` checks the file on DGX against the checksum saved during the build. Both `ssh` and `scp` use `-F "$lab/ssh_config"` to select the lab configuration, which defines the guest aliases and the jump through Dom0.

| Loop line | What it does |
|---|---|
| `for target in zena-lab-domu1 zena-lab-domu2; do` | Sets `target` to the first guest alias, then repeats the body for the second. |
| `printf '\n=== %s ===\n' "$target"` | Prints the current guest alias on DGX so you can attribute the output to the right guest. |
| `ssh ... 'mkdir -p "$HOME/zena-speed-ack"'` | Creates the deployment directory in the guest. The quoted command runs there, so `$HOME` is the guest account's home directory. `mkdir -p` also works if the directory already exists. |
| `scp ... "$target:zena-speed-ack/"` | Copies the binary and checksum file from the DGX build directory. The colon marks a remote destination, and `zena-speed-ack/` is relative to the guest account's home directory. |
| `ssh ... 'cd ... && sha256sum ... && chmod ... && test ... && pwd'` | Enters the guest's deployment directory, checks the transferred binary against the copied checksum, sets its owner execute bit, and tests whether the guest account can execute the file. `pwd` prints the destination after those checks succeed. |
| `done` | Ends the loop body. The shell moves to the next alias or finishes the loop. |

Expect `speed-ack: OK` on DGX and in each guest. With the lab's `root` account, each guest also prints `/root/zena-speed-ack`.

In the manual DGX run, `sha256sum -c speed-ack.sha256` reported `speed-ack: OK` on DGX and in both guests after transfer through Dom0. Both guests stored the files in `/root/zena-speed-ack`, and `test -x speed-ack` passed on each. Continue to the [speed exchange check](4_verify_speed_exchange.md) to verify that the deployed application can send and acknowledge the three readings.

If management SSH is unavailable, check that the guest's SSH service is running, that Dom0 can reach the management address, and that your lab permits jump-host forwarding. Use the approved transfer mechanism for that lab and run the same checksum inside each guest before continuing.
