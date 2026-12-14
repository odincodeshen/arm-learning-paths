---
title: Start the FVP and identify the Xen guests
weight: 2
layout: learningpathall
draft: true
---

## Get the software

If you already have a working RD-Aspen CFG2 Virtualization build and the host tools, go to [Start the virtual platform](#start-the-virtual-platform). For a first-time setup, use these sources.

| Component | Where to get it |
|---|---|
| Arm Zena CSS v2.2.1 and its reference stack | Follow the [official source checkout](https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#download) to get the Zena repository and use Kas to fetch the pinned Yocto layers. The [Virtualization Demo build](https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#virtualization-demo) produces the Xen, Dom0, and Linux guest images. Select RD-Aspen CFG2, Arm Automotive Solutions Demo, and Virtualization. |
| RD-Aspen CFG2 FVP model | The [v2.2.1 release notes](https://arm-zena-css.docs.arm.com/en/v2.2.1/releasenotes.html#dependencies) list FVP 11.31.25 and separate CFG2 downloads for Arm64 and x86 hosts. Choose the link for the host running FVP, which is Arm64 on DGX Spark. Follow the Arm download flow and the FVP license prompt in the build menu. |
| Build and console tools | Use the [host setup instructions](https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#build-host-environment-setup) for the Yocto build packages, Kas 4.8.1, tmux, and Telnet. |
| Tools for the C application | Follow the [Arm GCC install guide](https://learn.arm.com/install-guides/gcc/) for a native Arm Linux compiler. Use your Linux distribution's package manager to get binutils, the static C library, and the OpenSSH client (`ssh` and `scp`). |

## Start the virtual platform

Use an existing RD-Aspen CFG2 Virtualization build. If a private FVP instance is already running with this build, go to [Check the three Xen domains](#check-the-three-xen-domains).

Run the host commands in Bash on the Linux machine that runs FVP. Use the same host later for building and SSH deployment because the Dom0 SSH port is reached through that host's loopback address.

### Confirm that the existing build is CFG2 Virtualization

From the workspace where you ran Kas, run the checks below. The workspace contains `.config.yaml`, `build/`, and `layers/`. If you installed Kas in a virtual environment, activate it before running `kas --version`.

```sh
uname -m
command -v tmux
kas --version
grep -E '^[[:space:]]*(RD_ASPEN_VARIANT[[:space:]]*=|ARCHITECTURE_VIRTUALIZATION:)' .config.yaml
fvp_config=build/tmp_virtualization/deploy/images/fvp-rd-aspen/virtualization-image-fvp-rd-aspen.fvpconf
ls -lh "$fvp_config"
python3 -c 'import json, sys; from pathlib import Path; print("FVP model:", json.loads(Path(sys.argv[1]).read_text())["exe"])' "$fvp_config"
```

The operator's DGX output showed `aarch64`, `/usr/bin/tmux`, Kas `4.8.1`, `RD_ASPEN_VARIANT = "cfg2"`, and `ARCHITECTURE_VIRTUALIZATION: true`. The generated configuration resolved to an existing file and named `FVP_Zena_CSS_Cfg2`. If the variant or architecture setting differs, use the CFG2 Virtualization build linked under [Get the software](#get-the-software).

### Prepare five writable image copies

FVP can write to its disks and nonvolatile storage during a run. Give it a private copy of each writable input so the next lab can start from the same original build. This configuration points to five distinct images.

| Writable image | What it supplies to the FVP |
|---|---|
| Virtualization system disk | The boot and system files for running Xen and the Linux environment. |
| EFI capsule update disk | A separate disk for firmware-update content. |
| RSE OTP image | Backing storage for the Runtime Security Engine (RSE) one-time programmable memory. |
| RSE flash image | Flash storage used by the RSE. |
| AP flash image | Flash storage for the application processor (AP). |

Use tmux to keep the FVP launcher and its serial consoles in separate terminal windows within one session. When you run `runfvp -t tmux`, the launcher opens windows for the configured consoles. This lets you switch to `terminal_ns_uart0` to use the Primary Compute console while the model continues to run in the launcher window. [Arm FVP console setup](https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#fvp)

If you are outside tmux, run the following on the **Linux host**. The `-A` option attaches to `zena-speedack` if it already exists and starts it otherwise.

```sh
tmux new-session -A -s zena-speedack
```

In a host shell inside tmux, change to the Zena workspace directory where you ran Kas. This directory contains `build/` and `layers/`. Run the following block there. It uses Python 3 and GNU `cp`.

```sh
ZENA_FVP_PROJECT="$(pwd -P)"
python3 - "$ZENA_FVP_PROJECT" <<'PY'
import json
import subprocess
import sys
from pathlib import Path
from tempfile import mkdtemp

project = Path(sys.argv[1])
source = project / "build/tmp_virtualization/deploy/images/fvp-rd-aspen/virtualization-image-fvp-rd-aspen.fvpconf"
config = json.loads(source.read_text())
params = config["parameters"]
keys = [
    "ros.virtio_block0.image_path",
    "ros.virtio_block1.image_path",
    "css.smb.rseil.rse.lcm_nvm.raw_image",
]
for flash in ("css.smb.rseil.rse_flashloader", "ros.flash_loader"):
    keys += [f"{flash}.fname", f"{flash}.fnameWrite"]

run_dir = Path(mkdtemp(prefix="zena-speedack-"))
copies = {}
for key in keys:
    image = (source.parent / params[key]).resolve(strict=True)
    if image not in copies:
        dest = run_dir / f"{len(copies)}-{image.name}"
        subprocess.run(["cp", "--reflink=auto", "--sparse=always", "--", image, dest], check=True)
        copies[image] = dest
        print(f"Copied: {dest.name}")
    params[key] = str(copies[image])

private_config = run_dir / "private.fvpconf"
private_config.write_text(json.dumps(config))
print(f"Private config: {private_config}")
print(f"SSH forwarding: {params['ros.virtio_net.hostbridge.userNetPorts']}")
PY
```

### Read the script and its output

1. **Read the build configuration.** `python3 -` reads the script from the shell block, and `sys.argv[1]` receives the workspace path. The script opens the original `.fvpconf` and reads its `parameters` as JSON.
2. **Identify the writable paths.** The list contains seven parameter keys. Each flash image has a `fname` read path and a `fnameWrite` write path. In this build the two paths for each flash resolve to the same file, giving five distinct files.
3. **Create the copies.** `mkdtemp()` creates a unique run directory. `resolve(strict=True)` follows any symbolic links and requires the source to exist. The `copies` dictionary reuses an existing copy if another key points to the same file. GNU `cp` uses copy-on-write when the file systems support it and can keep zero-filled regions sparse. A copy error stops the script before it writes the new configuration.
4. **Write the private configuration.** The script updates the image paths in memory and saves the result to `private.fvpconf`. It reads the original configuration and images as sources. The SSH forwarding rule is carried over from the original configuration.

The DGX manual run produced the following output. Your temporary directory and image filenames can differ.

```output
Copied: 0-virtualization-image-fvp-rd-aspen-20261209201031.wic
Copied: 1-efi-capsule-update-disk-image-fvp-rd-aspen.img
Copied: 2-rse-otp-image.img
Copied: 3-rse-flash-image.img
Copied: 4-ap-flash-image.img
Private config: /tmp/zena-speedack-ka2f8oyy/private.fvpconf
SSH forwarding: 2222=22
```

Save the path after `Private config:` for the launcher. The forwarding value `2222=22` specifies host TCP port 2222 forwarding to Dom0's SSH port 22. Use the host port from your own output during deployment.

### Launch FVP with the private configuration

In the same tmux host shell, replace `/path/to/private.fvpconf` with the full path printed by your copy command. The last argument to `runfvp` selects the configuration that points at the copies.

```sh
private_fvpconf="/path/to/private.fvpconf"
cd "$ZENA_FVP_PROJECT" &&
test -r "$private_fvpconf" &&
KAS_WORK_DIR="$PWD" kas shell .config.yaml \
  -c "../layers/meta-arm/scripts/runfvp -t tmux --verbose \"$private_fvpconf\""
```

Use the full path to `kas` if it is installed in a virtual environment. In the DGX reference workspace, use `.venv-kas/bin/kas`.

### Select the Primary Compute console and sign in

The following screenshots are from the same DGX manual run. Use them to identify the console, the login prompt, and the Dom0 shell.

1. Open the tmux window list with **Ctrl+b**, then **w** if you use the default prefix. Highlight **PC Console - terminal_ns_uart0** and press **Enter**. Find the console by name because its window number can vary.

   ![The tmux window picker highlights PC Console - terminal_ns_uart0, with Linux startup messages in the preview.](images/step_03_tmux_primary_compute.png "Select the Primary Compute console")

2. Wait for `fvp-rd-aspen login:` in the console. The guest startup service may still show `Starting Xendomains` when the Linux login prompt appears.

   ![The EWAOL console on hvc0 shows the fvp-rd-aspen login prompt below the guest startup service message.](images/step_03_primary_compute_login.png "Linux login prompt during startup")

3. Sign in to Dom0 with the credentials for your lab. Xen messages that begin with `(XEN)` can appear between prompts. In the DGX run, `root@fvp-rd-aspen:~#` confirms that sign-in opened the Dom0 shell. Enter the Xen checks at this shell prompt.

   ![The console shows the root shell prompt after login to fvp-rd-aspen.](images/step_03_dom0_shell.png "Dom0 shell ready for the Xen checks")

Keep the temporary directory until the FVP has shut down.

## Check the three Xen domains

Run the following in **Dom0**, the Linux domain that manages the other two guests. On the reference image, `domu1` is the dashboard receiver and `domu2` is the source of the vehicle-speed data.

```text
Linux host running the CFG2 Fixed Virtual Platform (FVP)
└── Modelled Primary Compute running Xen
    ├── Dom0   Xen management and Open vSwitch
    ├── domu1  Linux guest with the speed receiver and heartbeat
    └── domu2  Linux guest with the speed sender

Host SSH → Dom0 → guest eth0 management interfaces
domu2 ethsi1 → Dom0 Open vSwitch (VLAN 200) → domu1 ethsi1
domu1 sends the application ACK back on the same TCP connection.
```

```sh
systemctl is-active xendomains
xl list
ovs-vsctl --columns=name,tag find Port name=domu1.ethsi1
ovs-vsctl --columns=name,tag find Port name=domu2.ethsi1
```

If `xendomains` reports `activating`, let it finish and repeat the checks. The DGX manual run returned the following.

```output
active
Name                                        ID   Mem VCPUs      State   Time(s)
Domain-0                                     0  1024     1     r-----       9.8
domu1                                        1  1024     2     -b----       6.3
domu2                                        2  1024     1     -b----       6.1
name                : domu1.ethsi1
tag                 : 200
name                : domu2.ethsi1
tag                 : 200
```

- **Startup service.** `active` confirms the state of the `xendomains` service. Use the domain list to confirm that Xen has both guests.
- **Domain list.** `Domain-0` is the management domain with ID `0`. The dashboard guest `domu1` has ID `1` and two vCPUs. The speed-source guest `domu2` has ID `2` and one vCPU. This run reported `1024` in the memory column for each domain.
- **State and time.** `r-----` means the domain was running when sampled. `-b----` is a blocked state, which can occur when a guest is idle or waiting for I/O. `Time(s)` is cumulative run time accounted for by Xen. Expect the state and time to vary between samples. [Xen `xl` reference](https://xenbits.xen.org/docs/4.21-testing/man/xl.1.html)
- **Network configuration.** Both Open vSwitch ports for `ethsi1` show VLAN tag `200`. This verifies the switch configuration. The speed exchange later verifies TCP delivery and the application ACK.

### Check each guest from its console

From Dom0, attach to the first guest:

```sh
xl console -e '^g' domu1
```

`xl console` attaches the guest console inside the current tmux window. The window list (**Ctrl+b**, then **w** with the default prefix) still displays `terminal_ns_uart0`. Use the Linux prompt to tell where your commands run. In the DGX lab, `root@fvp-rd-aspen:~#` is Dom0 and `root@domu1:~#` is the first guest.

The DGX run displayed a Linux banner ending in `domu1 hvc0` after reaching `Multi-User System`. If the console is idle at the banner, press **Enter** once to display the login prompt. Sign in with the credentials for your lab, then run:

```sh
hostname
uname -m
```

The DGX manual run reported `domu1` and `aarch64`. Press **Ctrl+g**, the detach key selected by `-e '^g'`, to return to the Dom0 shell in the same tmux window.

From the Dom0 prompt (`root@fvp-rd-aspen:~#` in this lab), attach to the second guest:

```sh
xl console -e '^g' domu2
```

- `xl` is the Xen management tool that you run in Dom0.
- `console` attaches your keyboard and terminal to the guest's text console so you can see its output and sign in.
- `-e '^g'` sets **Ctrl+g** as the key to detach from the guest console. `^g` is the notation passed to `xl` for that key combination. [Xen `xl console` reference](https://xenbits.xen.org/docs/4.21-testing/man/xl.1.html)
- `domu2` is the target Xen domain name. It is the guest listed by `xl list`.

Sign in and repeat `hostname` and `uname -m`. The DGX manual run showed `root@domu2:~#` and returned `domu2` and `aarch64`. This confirms that both guests are accessible and run 64-bit Arm Linux.

From `root@domu2:~#`, press **Ctrl+g** directly. When `root@fvp-rd-aspen:~#` reappears, you are back in Dom0 in the same tmux window. The guest continues to run. Leave the FVP running and use a separate terminal on the host to [build the speed application](2_build_speed_app.md).
