---
title: Advanced exercise - rebuild the one-command cockpit demo
weight: 8
layout: learningpathall
draft: true
hide_from_navpane: true
---

## Recreate the demo from the six Python listings

This optional exercise uses the same TCP send-and-acknowledge scenario as the C lab. The sender and receiver in the recovery harness run as shell code inside the guests. Copy the six Python listings into the same directory to recreate the harness from this page.

## How the six files work together

`run_cockpit_demo.py` is the file you run on DGX. The other five files supply the actions it uses during the experiment.

| File | What it does |
|---|---|
| `run_cockpit_demo.py` | Reads the command-line options, starts the run and opens the experiment, console and FVP logs. It calls the cleanup code when the run ends and returns an exit status. |
| `fvp_session.py` | Prepares private copies of the writable FVP images, supplies the Dom0 SSH settings and waits for Dom0 to respond. It also shuts down the FVP at the end. |
| `guest_console.py` | Runs commands in Dom0 over SSH and opens each guest console with `xl console`. It checks Xen domains and VLAN ports and records when Dom0 requests a reboot and Xen reports the new guest ID. |
| `speed_telemetry.py` | Starts the dashboard and heartbeat in `domu1`, sends the initial speeds from `domu2` and checks the ACK. It also prepares the service that sends new readings automatically when `domu2` boots again. |
| `boot_diagnostics.py` | Watches for network readiness and the first recovery ACK. The optional profiling modes collect boot milestones, systemd evidence and A/B measurements. |
| `cockpit_checks.py` | Runs the speed exchange and reboot checks in order. It verifies that the dashboard and heartbeat stay active, checks the recovered readings and removes the guest test setup. |

Dom0 is the Linux management domain. `domu1` runs the dashboard, and `domu2` supplies the speed data. An ACK is the dashboard's reply confirming how many readings it received.

![Nine steps from the DGX command and FVP startup through speed transfer, both ACK checks, guest restart, and cleanup.](images/cockpit_flow.svg)

### Trace the flow in Python and in the DGX log

Match each numbered box to the row below. Find the named function in its Python listing, then check the matching line numbers in the reference extracts. The line numbers are for the DGX run on 14 December 2026 with one reboot. [DGX recovery log extracts](6_dgx_reference_results.md#cockpit-recovery-on-dgx)

| Flow step | Python functions to read | `demo.log` evidence |
|---|---|---|
| **1. Start the demo** | `run_cockpit_demo.main()` reads the arguments, creates the run directory and calls `run()`, which opens the three logs. | **1** gives the evidence directory for this run. |
| **2. Start FVP** | `run_cockpit_demo.run()` calls `fvp_session.copy_boot_configuration()` to prepare private images and then starts `runfvp` with `subprocess.Popen()`. | **2** records the launch and the Dom0 SSH port. The reply at **3–4** confirms that Dom0 is reachable. |
| **3. Wait for Dom0 and the guests** | `fvp_session.wait_for_dom0()` polls SSH. `cockpit_checks.verify_cockpit()` then checks systemd, `xendomains`, and calls `guest_console.verify_domains()` and `verify_vlan()`. | **3–11** show `running`, `active` and all three domains. **12–17** show VLAN tag `200` on both guest ports. |
| **4. Send the baseline speeds** | `speed_telemetry.start_dashboard()` starts the listener and heartbeat. `speed_telemetry.send_telemetry()` runs the sender in `domu2`. | **38–45** show the listener and heartbeat starting. **52–62** show the sender's route, command and three sent values. **73–83** confirm the TCP peer and the three speeds displayed by `domu1`. |
| **5. Check the baseline ACK** | `speed_telemetry.start_dashboard()` installs the receiver shell code that returns the ACK. `speed_telemetry.send_telemetry()` checks that the reply counts all three readings. | **27–37** show the receiver code. **58** is the actual reply seen by `domu2`: `ACK samples=3`. |
| **6. Restart `domu2`** | `cockpit_checks.verify_cockpit()` calls `guest_console.Demo.reboot_sender()`. It calls `speed_telemetry.dashboard_state()` before and after the reboot request to check the `domu1` boot ID, processes and heartbeat. | **95–115** show the reboot command, the new domain ID `3` and the heartbeat increasing from `22` to `28` with the same boot ID and process IDs. |
| **7. Resume speed transmission** | Before the reboot, `speed_telemetry.install_recovery_service()` calls `recovery_overlay()` to add the sender and its systemd service to the private guest boot image. After boot, the service sends the readings. `cockpit_checks.verify_recovery_service()` checks the new Linux boot ID and service result. | **67–69** show service installation. **118** marks network readiness. Compare the boot IDs at **51** and **126**. **132–134** show that the service completed successfully, and **167–169** show the new speeds on the dashboard. |
| **8. Check the recovery ACKs** | `cockpit_checks.verify_recovery_service()` attaches to the console before login and calls `boot_diagnostics.observe_recovery()` to validate each ACK. `cockpit_checks.verify_cockpit()` then checks the dashboard again. | **119–122** show an ACK for each of `18`, `35`, and `51 km/h` and the first ACK time of `139.472 s`. **170–183** confirm the same dashboard processes, heartbeat `47` and `TRIAL 1/1 PASS`. |
| **9. Clean up and shut down** | `cockpit_checks.verify_cockpit()` removes the dashboard test processes, address and files. `run_cockpit_demo.run()` calls `fvp_session.stop_fvp()` and then exits the temporary-directory context, which removes the private image copies. | **184–200** show guest cleanup. **201–203** show the shutdown request, exit status `0` and the final `PASS`. |

After your own run, inspect its `demo.log` with `nl -ba demo.log` from the evidence directory printed by the runner. Look for the same event names and outcomes.

## Prepare your DGX workspace

Use the RD-Aspen CFG2 Virtualization build from the core lab. On the DGX reference setup, Python and `pexpect` are available through the existing Kas virtual environment. The runner also uses OpenSSH client, GNU `cp` and `cpio`. Use a DGX terminal outside the FVP, and shut down any manual FVP instance using the same build before starting the automated run.

Set `ZENA_FVP_PROJECT` to the absolute path that contains your `build/` and `layers/` directories. Change the example if your checkout is elsewhere. Use a Python 3 interpreter with `pexpect` installed.

```sh
export ZENA_FVP_PROJECT="/path/to/zena-workspace"
demo_python="$ZENA_FVP_PROJECT/.venv-kas/bin/python"
mkdir -p "$HOME/zena-cockpit-lesson"
cd "$HOME/zena-cockpit-lesson"
"$demo_python" -c 'import pexpect'
command -v ssh cpio
test -f "$ZENA_FVP_PROJECT/layers/meta-arm/scripts/runfvp"
test -f "$ZENA_FVP_PROJECT/build/tmp_virtualization/deploy/images/fvp-rd-aspen/virtualization-image-fvp-rd-aspen.fvpconf"
```

Keep this terminal open so the environment variable and interpreter path are available for the run. Copy the contents of each Python listing into the named file. Each file starts with a docstring. Preserve the indentation and trailing newlines throughout the embedded shell scripts.

If you have this page as a Markdown source file, you can extract all six listings at once. Save it as `rebuild-cockpit-demo.md` in the current directory and run the following command. It stops if any destination already exists.

```sh
"$demo_python" - <<'PY'
import re
from pathlib import Path

document = Path("rebuild-cockpit-demo.md").read_text(encoding="utf-8")
listings = re.findall(r"^### `([a-z][a-z_]*\.py)`\n\n```python\n(.*?)^```$", document, re.M | re.S)
if len(listings) != 6 or len({filename for filename, _ in listings}) != 6:
    raise SystemExit("Expected six distinct Python files in the Markdown chapter.")
if any(Path(filename).exists() for filename, _ in listings):
    raise SystemExit("Use a directory without the six Python destination files.")
for filename, source in listings:
    with Path(filename).open("x", encoding="utf-8") as output:
        output.write(source)
    print(filename)
PY
```

## 1. Prepare the private FVP session

Copy each writable disk, flash and OTP image into a per-run directory. Redirect the FVP configuration to those copies. This module also waits for Dom0 SSH and shuts down the FVP process it started. The SSH settings match the disposable reference FVP reached through the local forwarded port.

### `fvp_session.py`

```python
"""Prepare private CFG2 images and manage the FVP lifecycle."""

import json
import os
import signal
import subprocess
import time
from pathlib import Path

PROJECT = Path(os.environ.get("ZENA_FVP_PROJECT", Path(__file__).resolve().parent)).expanduser().resolve()
CONFIG = PROJECT / "build/tmp_virtualization/deploy/images/fvp-rd-aspen/virtualization-image-fvp-rd-aspen.fvpconf"
RUNFVP = PROJECT / "layers/meta-arm/scripts/runfvp"
FLASH_KEYS = ("css.smb.rseil.rse_flashloader", "ros.flash_loader")
MUTABLE_IMAGES = (
    "ros.virtio_block0.image_path",
    "ros.virtio_block1.image_path",
    "css.smb.rseil.rse.lcm_nvm.raw_image",
)

def require(condition, message):
    if not condition:
        raise RuntimeError(message)


def copy_boot_configuration(work, ssh_port):
    config = json.loads(CONFIG.read_text())
    require(config["exe"] == "FVP_Zena_CSS_Cfg2", "Expected a CFG2 FVP configuration.")
    parameters = config["parameters"]
    copies = {}

    # Redirect both the read and write paths for the flash images.
    mutable = [*MUTABLE_IMAGES]
    for flash in FLASH_KEYS:
        mutable.extend([f"{flash}.fname", f"{flash}.fnameWrite"])
    for key in mutable:
        value = Path(parameters[key])
        source = (CONFIG.parent / value).resolve(strict=True)
        if source not in copies:
            destination = work / f"{len(copies)}-{source.name}"
            subprocess.run(["cp", "--reflink=auto", "--sparse=always", "--", source, destination], check=True)
            copies[source] = destination
        parameters[key] = str(copies[source])
    parameters["ros.virtio_net.hostbridge.userNetPorts"] = f"{ssh_port}=22"

    # runfvp resolves relative image paths against the configuration's directory.
    # The generated CFG2 configuration uses absolute paths for the remaining inputs.
    runtime_config = work / "cockpit.fvpconf"
    runtime_config.write_text(json.dumps(config))
    return runtime_config


def management_ssh(port):
    return [
        "ssh", "-F", "/dev/null", "-l", "root", "-p", str(port),
        "-o", "ConnectTimeout=5", "-o", "BatchMode=yes", "-o", "PreferredAuthentications=none",
        "-o", "StrictHostKeyChecking=no", "-o", "UserKnownHostsFile=/dev/null", "-o", "LogLevel=ERROR",
    ]


def wait_for_dom0(ssh, fvp):
    deadline = time.monotonic() + 900
    while time.monotonic() < deadline:
        require(fvp.poll() is None, f"FVP exited before Dom0 was reachable (status {fvp.returncode}).")
        try:
            probe = subprocess.run(
                [*ssh, "127.0.0.1", "hostname"], capture_output=True, text=True, timeout=10,
            )
        except subprocess.TimeoutExpired:
            continue
        if probe.returncode == 0:
            require(probe.stdout.strip() == "fvp-rd-aspen", "Unexpected host on the FVP SSH port.")
            return
        time.sleep(5)
    raise RuntimeError("Dom0 SSH did not become available within 15 minutes.")


def stop_fvp(fvp, demo, dom0_ready):
    if fvp.poll() is not None:
        return fvp.returncode == 0
    if dom0_ready:
        try:
            demo.dom0("systemctl poweroff", timeout=30)
            fvp.wait(timeout=180)
            demo.log(f"FVP launcher exited after poweroff (status {fvp.returncode}).")
            return fvp.returncode == 0
        except (RuntimeError, subprocess.TimeoutExpired) as error:
            demo.log(f"Graceful FVP shutdown did not complete: {error}")
    if fvp.poll() is None:
        fvp.send_signal(signal.SIGINT)
        try:
            fvp.wait(timeout=20)
        except subprocess.TimeoutExpired:
            os.killpg(fvp.pid, signal.SIGTERM)
            try:
                fvp.wait(timeout=10)
            except subprocess.TimeoutExpired:
                os.killpg(fvp.pid, signal.SIGKILL)
                fvp.wait()
    demo.log(f"Stopped the FVP launcher started by this run (status {fvp.returncode}).")
    return False
```

## 2. Connect to Dom0 and the two guests

Run management commands over SSH and enter each guest through `xl console`. The console code checks the guest hostname and remote command status, then detaches with Ctrl+g. It also marks when Dom0 requests a reboot and when Xen reports a new domain ID.

### `guest_console.py`

```python
"""Execute commands in Dom0 and attach to the Xen guest consoles."""

import re
import subprocess
import time
from contextlib import contextmanager

import pexpect

from fvp_session import require

REBOOT_MARKER = "ZENA_DOM0_REBOOT_REQUEST"
DOMAIN_MARKER = "ZENA_XEN_DOMAIN_VISIBLE"
DOMAINS = {"Domain-0": (0, 1024, 1), "domu1": (1, 1024, 2), "domu2": (2, 1024, 1)}

class Demo:
    def __init__(self, ssh, summary, transcript):
        self.ssh = ssh
        self.summary = summary
        self.transcript = transcript

    def log(self, message):
        print(message, file=self.summary, flush=True)
        print(message, flush=True)

    def dom0(self, command, timeout=45, input_data=None):
        self.log(f"[Dom0] $ {command}")
        result = subprocess.run(
            [*self.ssh, "127.0.0.1", command], input=input_data, capture_output=True, timeout=timeout,
        )
        stdout = result.stdout.decode(errors="replace")
        stderr = result.stderr.decode(errors="replace")
        self.transcript.write(f"\n[Dom0] $ {command}\n{stdout}{stderr}")
        output = stdout.strip()
        if output:
            self.log(output)
        require(result.returncode == 0, f"Dom0 command failed ({result.returncode}): {stderr.strip()}")
        return output

    def reboot_sender(self, old_id):
        self.log("[Dom0] $ xl reboot domu2")
        command = rf"""set -e
printf '%s\n' {REBOOT_MARKER}
xl reboot domu2
attempts=0
while [ "$attempts" -lt 200 ]; do
    domain_id=$(xl domid domu2 2>/dev/null) || domain_id=
    case "$domain_id" in
        ''|*[!0-9]*|{old_id}) ;;
        *) printf '{DOMAIN_MARKER} domain_id=%s\n' "$domain_id"; exit 0 ;;
    esac
    attempts=$((attempts + 1))
    sleep 0.2
done
exit 1"""
        with pexpect.spawn(
            self.ssh[0], [*self.ssh[1:], "127.0.0.1", command],
            encoding="utf-8", codec_errors="replace", timeout=45,
        ) as console:
            console.logfile_read = self.transcript
            console.expect(rf"(?:^|[\r\n]){REBOOT_MARKER}[\r\n]")
            started = time.monotonic_ns()
            self.log(f"{REBOOT_MARKER} DGX monotonic_ns={started}")
            console.expect(rf"(?:^|[\r\n]){DOMAIN_MARKER} domain_id=(\d+)[\r\n]", timeout=240)
            visible = time.monotonic_ns()
            new_id = int(console.match[1])
            self.log(f"{DOMAIN_MARKER} domain_id={new_id} DGX monotonic_ns={visible}")
            console.expect(pexpect.EOF)
        require(console.exitstatus == 0 and new_id != old_id, "Xen did not report a new domu2 ID.")
        return started, new_id, visible

    @contextmanager
    def guest(self, name, login_timeout=120, before_login=None):
        self.log(f"[Dom0] $ xl console -e '^g' {name}")
        console = pexpect.spawn(
            self.ssh[0], ["-tt", *self.ssh[1:], "127.0.0.1", f"xl console -e '^g' {name}"],
            encoding="utf-8", codec_errors="replace", dimensions=(50, 220), timeout=120,
        )
        console.logfile_read = self.transcript
        shell = GuestShell(name, console, self.log)
        try:
            if before_login is not None:
                before_login(console)
            # A console can already be at a login prompt when xl attaches.
            time.sleep(3)
            console.sendline("")
            match = console.expect(
                [rf"(?:^|[\r\n]){name} login:[ \t]*", shell.prompt], timeout=login_timeout,
            )
            if match == 0:
                console.sendline("root")
                console.expect(shell.prompt)
            # Discard duplicate prompts left by login or the initial newline.
            console.sendline("echo ZENA_SHELL_READY")
            console.expect(r"(?:^|[\r\n])ZENA_SHELL_READY[\r\n]")
            console.expect(shell.prompt)
            require(shell.run("hostname") == name, f"Unexpected guest connected for {name}.")
            yield shell
            console.sendcontrol("g")
            console.expect(pexpect.EOF, timeout=60)
            console.close()
            require(console.exitstatus == 0, f"{name} console did not detach cleanly.")
        finally:
            console.close(force=True)


class GuestShell:
    def __init__(self, name, console, log):
        self.name = name
        self.console = console
        self.log = log
        self.prompt = rf"root@{name}:[^\r\n#]*#[ \t]*"

    def run(self, command):
        lines = command.strip().splitlines()
        self.log(f"[{self.name}] $ {lines[0]}")
        self.console.sendline(lines[0])
        for line in lines[1:]:
            self.console.expect(r"(?:^|[\r\n])> ")
            self.console.sendline(line)
        self.console.expect(self.prompt)
        output = re.sub(r"\x1b\[[0-?]*[ -/]*[@-~]", "", self.console.before).replace("\r", "")
        output = "\n".join(line for line in output.strip().splitlines() if line.strip() != lines[-1]).strip()
        if output:
            self.log(output)
        self.console.sendline("printf '__CFG2_EXIT_%s__\\n' \"$?\"")
        self.console.expect(r"(?:^|[\r\n])__CFG2_EXIT_(\d+)__[\r\n]")
        status = self.console.match[1]
        self.console.expect(self.prompt)
        require(status == "0", f"{self.name}: {lines[0]} returned {status}.")
        return output


def verify_domains(demo, expected=DOMAINS):
    output = demo.dom0("xl list")
    found = {
        name: (int(domid), int(memory), int(vcpus))
        for name, domid, memory, vcpus in re.findall(
            r"(?m)^(Domain-0|domu1|domu2)\s+(\d+)\s+(\d+)\s+(\d+)\s+", output,
        )
    }
    require(found == expected, f"Unexpected Xen domain configuration: {found!r}.")


def verify_vlan(demo, name):
    port = demo.dom0(f"ovs-vsctl --columns=name,tag find Port name={name}.ethsi1")
    require(re.search(r"(?m)^tag\s*:\s*200$", port), f"{name}.ethsi1 is not on VLAN 200.")
```

## 3. Build the speed exchange and recovery service

Start the dashboard and heartbeat in `domu1`, send the baseline speeds from `domu2`, and check the reply. Package a systemd service and its sender into an initramfs overlay for the private copy of `domu2`. After reboot the service can send three new speed readings without an interactive login.

### `speed_telemetry.py`

```python
"""Send speed samples, check the receiver and prepare automatic recovery."""

import gzip
import hashlib
import re
import shutil
import subprocess
import tempfile
from pathlib import Path

from fvp_session import PROJECT, require

SYSTEMD_ANALYZE_BINARY = (
    PROJECT / "build/tmp_virtualization/work/cortexa720-poky-linux/systemd/257.4"
    / "packages-split/systemd-analyze/usr/bin/systemd-analyze"
)
GUEST_SYSTEMD_ANALYZE = "/usr/bin/zena-systemd-analyze"
SENDER = "192.0.2.2"
RECEIVER = "192.0.2.1"
TCP_PORT = 42000
SPEEDS = ("0", "42", "63")
RECOVERY_SPEEDS = ("18", "35", "51")
BOOT_ID = "cat /proc/sys/kernel/random/boot_id"
RECOVERY_UNIT = "zena-recovery-telemetry.service"
NETWORK_MARKER = "ZENA_GUEST_NETWORK_READY"
NETWORK_DETAILS = f"interface=ethsi1 ipv4={SENDER}/30"
RECEIVER_PROGRAM = r"""display_log=$1
count=0
while IFS= read -r speed; do
    case "$speed" in
        ''|*[!0-9]*) exit 1 ;;
    esac
    printf 'Dashboard: speed = %s km/h\n' "$speed" >> "$display_log"
    count=$((count + 1))
done
printf 'ACK samples=%s\n' "$count"
"""

def configure_guest(guest, own_ip, peer_ip):
    guest.run(f"ip -4 address add {own_ip}/30 dev ethsi1")
    route = guest.run(f"ip -4 route get {peer_ip}")
    require("dev ethsi1" in route and f"src {own_ip}" in route, f"Unexpected route to {peer_ip}.")


def start_dashboard(demo):
    with demo.guest("domu1") as guest:
        configure_guest(guest, RECEIVER, SENDER)
        guest.run("demo_dir=$(mktemp -d /tmp/zena-dashboard.XXXXXX)")
        guest.run(f"""cat > "$demo_dir/receive.sh" <<'EOF'
{RECEIVER_PROGRAM}EOF""")
        require(guest.run('cat "$demo_dir/receive.sh"') == RECEIVER_PROGRAM.strip(), "Receiver script was truncated.")
        guest.run(fr"""systemd-socket-activate -l {RECEIVER}:{TCP_PORT} --inetd -a \
/bin/sh "$demo_dir/receive.sh" "$demo_dir/display.log" \
> "$demo_dir/listener.log" 2>&1 &""")
        guest.run("receiver_pid=$!")
        listener = guest.run('cat "$demo_dir/listener.log"')
        require(f"Listening on {RECEIVER}:{TCP_PORT}" in listener, "The dashboard TCP listener did not start.")
        guest.run(r"""(
sequence=0
while :; do
    sequence=$((sequence + 1))
    printf 'Heartbeat %s\n' "$sequence"
    sleep 1
done
) > "$demo_dir/heartbeat.log" &""")
        guest.run("heartbeat_pid=$!")


def send_telemetry(demo, speeds):
    with demo.guest("domu2", login_timeout=240) as guest:
        boot_id = guest.run(BOOT_ID)
        require(re.fullmatch(r"[0-9a-f-]{36}", boot_id), "Failed to read domu2 boot ID.")
        configure_guest(guest, SENDER, RECEIVER)
        guest.run("sent_log=$(mktemp)")
        ack = guest.run(
            rf"""for speed in {' '.join(speeds)}; do
    printf '%s\n' "$speed"
    sleep 1
done | tee "$sent_log" | busybox nc {RECEIVER} {TCP_PORT}"""
        )
        require(ack == f"ACK samples={len(speeds)}", f"Unexpected dashboard ACK: {ack!r}.")
        sent = guest.run('cat "$sent_log"').splitlines()
        require(tuple(sent) == speeds, f"Unexpected telemetry samples: {sent!r}.")
        guest.run(f"ip -4 address del {SENDER}/30 dev ethsi1")
        guest.run('rm -- "$sent_log"')
        require(f"{SENDER}/30" not in guest.run("ip -4 -br addr show dev ethsi1"), "Sender address was not removed.")
        return boot_id


def recovery_overlay(profile_boot, profile_systemd):
    before_ipv4 = r"""printf '%s\n' ZENA_NETWORKD_READY > /dev/hvc0
until read -r carrier 2>/dev/null < /sys/class/net/ethsi1/carrier && [ "$carrier" = 1 ]; do
    sleep 0.1
done
printf '%s\n' 'ZENA_VIF_CARRIER_READY interface=ethsi1 carrier=1' > /dev/hvc0
""" if profile_boot else ""
    after_ipv4 = (
        "printf '%s\\n' 'ZENA_VIF_IPV4_ROUTABLE interface=ethsi1' > /dev/hvc0\n"
        if profile_boot else ""
    )
    sender = rf"""#!/bin/sh
set -eu
{before_ipv4}/usr/lib/systemd/systemd-networkd-wait-online --interface=ethsi1:routable --ipv4 --timeout=30
{after_ipv4}ip -4 address add {SENDER}/30 dev ethsi1
trap 'ip -4 address del {SENDER}/30 dev ethsi1' EXIT
ip -4 route get {RECEIVER} from {SENDER} oif ethsi1 >/dev/null
printf '%s\n' '{NETWORK_MARKER} {NETWORK_DETAILS}' > /dev/hvc0
for speed in {' '.join(RECOVERY_SPEEDS)}; do
    ack=$(printf '%s\n' "$speed" | busybox nc {RECEIVER} {TCP_PORT})
    if [ "$ack" != "ACK samples=1" ]; then
        printf 'Recovery telemetry did not receive an ACK for %s km/h\n' "$speed" >&2
        exit 1
    fi
    printf 'ZENA_RECOVERY_ACK speed=%s samples=1\n' "$speed" | tee /dev/hvc0
done
"""
    unit = """[Unit]
Description=Zena cockpit automatic recovery telemetry
Wants=systemd-networkd.service
After=systemd-networkd.service

[Service]
Type=oneshot
ExecStart=/bin/sh /etc/zena-recovery-telemetry.sh
RemainAfterExit=yes
TimeoutStartSec=65s

[Install]
WantedBy=multi-user.target
"""
    with tempfile.TemporaryDirectory(prefix="cfg2-recovery-overlay-") as temporary:
        root = Path(temporary)
        sender_path = Path("etc/zena-recovery-telemetry.sh")
        unit_path = Path("etc/systemd/system") / RECOVERY_UNIT
        wants_path = unit_path.parent / "multi-user.target.wants" / RECOVERY_UNIT
        (root / wants_path.parent).mkdir(parents=True)
        (root / sender_path).write_text(sender)
        (root / unit_path).write_text(unit)
        (root / wants_path).symlink_to(f"../{RECOVERY_UNIT}")
        members = [sender_path, unit_path, wants_path]
        if profile_systemd:
            binary_path = Path(GUEST_SYSTEMD_ANALYZE.lstrip("/"))
            (root / binary_path.parent).mkdir(parents=True)
            shutil.copyfile(SYSTEMD_ANALYZE_BINARY, root / binary_path)
            (root / binary_path).chmod(0o755)
            members.append(binary_path)
        result = subprocess.run(
            ["cpio", "--quiet", "--create", "--format=newc", "--owner=0:0"], cwd=root,
            input="".join(f"{path}\n" for path in members).encode(),
            capture_output=True, check=True,
        )
    return gzip.compress(result.stdout, mtime=0)


def install_recovery_service(demo, profile_boot, profile_systemd):
    # Dom0 is running from this run's private disk. Its current domu2 has
    # already booted, so the additional initramfs member takes effect on reboot.
    overlay = recovery_overlay(profile_boot, profile_systemd)
    command = (
        "set -e; initramfs=/usr/share/doms/domu2.cpio.gz; "
        'test -f "$initramfs"; cat >> "$initramfs"; '
        f'tail -c {len(overlay)} "$initramfs" | sha256sum'
    )
    digest = demo.dom0(command, timeout=60, input_data=overlay).split()
    require(digest and digest[0] == hashlib.sha256(overlay).hexdigest(), "Recovery initramfs overlay checksum mismatch.")
    demo.log(f"Installed {RECOVERY_UNIT} into the private domu2 initramfs ({len(overlay)} bytes).")


def verify_dashboard(guest, speeds, connections):
    listener = guest.run('cat "$demo_dir/listener.log"')
    peer = rf"Connection from {re.escape(SENDER)}:\d+ to {re.escape(RECEIVER)}:{TCP_PORT}\b"
    require(len(re.findall(peer, listener)) == connections, "Unexpected number of dashboard TCP connections.")
    displayed = guest.run('cat "$demo_dir/display.log"').splitlines()
    expected = [f"Dashboard: speed = {value} km/h" for value in speeds]
    require(displayed == expected, f"Dashboard mismatch: expected {expected!r}, got {displayed!r}.")


def dashboard_state(guest):
    guest.run('kill -0 "$receiver_pid" "$heartbeat_pid"')
    boot_id = guest.run(BOOT_ID)
    processes = guest.run('printf "listener_pid=%s heartbeat_pid=%s\n" "$receiver_pid" "$heartbeat_pid"')
    heartbeat = int(guest.run('wc -l < "$demo_dir/heartbeat.log"'))
    return (boot_id, processes), heartbeat
```

## 4. Observe boot and A/B milestones

Read boot milestones and ACKs from the console. Use DGX monotonic time for elapsed recovery and Guest timestamps for the mount delay. In A/B mode both groups use the same debug settings. Only B raises the mount-monitor burst to 50 through the private guest boot arguments.

### `boot_diagnostics.py`

```python
"""Capture boot milestones and compare systemd mount settings."""

import re
import shlex
import time

from fvp_session import require
from speed_telemetry import GUEST_SYSTEMD_ANALYZE, NETWORK_DETAILS, NETWORK_MARKER, RECOVERY_SPEEDS

MOUNT_DEBUG_ARGS = (
    "systemd.log_level=debug", "systemd.log_target=kmsg", "systemd.log_ratelimit_kmsg=0",
    "systemd.show_status=yes", "printk.devkmsg=on", "printk.time=1", "log_buf_len=8M", "loglevel=7",
)
MOUNT_BURST_KEY = "SYSTEMD_DEFAULT_MOUNT_RATE_LIMIT_BURST"
MOUNT_BURST_B = 50
BOOT_MILESTONES = (
    ("kernel_start", r"Booting Linux on physical CPU [^\r\n]+"),
    ("netfront_init", r"xen_netfront: Initialising Xen virtual ethernet driver"),
    ("init_exec", r"Run /init as init process"),
    ("systemd_start", r"systemd\[1\]: systemd [^\r\n]+running in system mode[^\r\n]*"),
    ("sysinit", r"Reached target (?:\x1b\[[0-9;]*m)*System Initialization(?:\x1b\[[0-9;]*m)*\."),
    ("networkd", r"ZENA_NETWORKD_READY"),
    ("carrier", r"ZENA_VIF_CARRIER_READY interface=ethsi1 carrier=1"),
    ("ipv4", r"ZENA_VIF_IPV4_ROUTABLE interface=ethsi1"),
)

def enable_mount_debug(demo, arm=None):
    # Reboot uses Xen's saved domain configuration, not just the config on disk.
    boot_args = list(MOUNT_DEBUG_ARGS)
    if arm == "B":
        # Linux passes this bare assignment to /init in its process environment.
        boot_args.append(f"{MOUNT_BURST_KEY}={MOUNT_BURST_B}")
    append_args = shlex.quote('/^[[:space:]]*extra[[:space:]]*=/s/"$/ ' + " ".join(boot_args) + '"/')
    demo.dom0(
        'set -e; cfg=$(mktemp); trap \'rm -f "$cfg"\' EXIT; '
        f'sed {append_args} /etc/xen/auto/domu2.cfg > "$cfg"; '
        'grep -E "^[[:space:]]*extra[[:space:]]*=.*systemd.log_target=kmsg" "$cfg"; '
        'xl config-update domu2 "$cfg"'
    )


def observe_recovery(demo, console, started, profile_boot):
    deadline = time.monotonic() + 300
    boot_events = {}
    if profile_boot:
        for event, pattern in BOOT_MILESTONES:
            console.expect(pattern + r"[\r\n]", timeout=max(0, deadline - time.monotonic()))
            boot_events[event] = time.monotonic_ns()
            demo.log(f"BOOT_EVENT {event} DGX monotonic_ns={boot_events[event]}")

    console.expect(rf"(?:^|[\r\n]){NETWORK_MARKER} {re.escape(NETWORK_DETAILS)}[\r\n]",
                   timeout=max(0, deadline - time.monotonic()))
    network_ready_ns = time.monotonic_ns()
    demo.log(f"{NETWORK_MARKER} {NETWORK_DETAILS} DGX monotonic_ns={network_ready_ns}")
    first_ack_ns = None
    for index, speed in enumerate(RECOVERY_SPEEDS):
        console.expect(
            r"(?:^|[\r\n])ZENA_RECOVERY_ACK speed=(\d+) samples=(\d+)[\r\n]",
            timeout=max(0, deadline - time.monotonic()),
        )
        observed = time.monotonic_ns()
        require(console.match[1] == speed and console.match[2] == "1", "Unexpected automatic recovery ACK.")
        demo.log(f"Automatic ACK: speed={speed} km/h, samples=1, DGX monotonic_ns={observed}.")
        if index == 0:
            first_ack_ns = observed
            demo.log(f"Reboot to first recovery ACK (DGX wall time): {(observed - started) / 1e9:.3f} s.")
    return network_ready_ns, first_ack_ns, boot_events


def collect_sysinit_evidence(guest):
    analyze = f"LC_ALL=C SYSTEMD_COLORS=0 {GUEST_SYSTEMD_ANALYZE} --no-pager"
    guest.run(f"{analyze} --version")
    chain = guest.run(f"{analyze} critical-chain sysinit.target")
    blame = guest.run(f"{analyze} blame")
    units = re.findall(r"(?m)^(?:  |[|│] )*(?:[|`]-|[└├]─)?([\w@:.\\-]+)\s+@", chain)
    slowest = re.findall(r"(?m)^\s*(?:\d+(?:\.\d+)?(?:min|ms|us|s)\s+)+([\w@:.\\-]+)$", blame)
    require("sysinit.target" in units and slowest, "Missing sysinit critical chain or blame unit timings.")
    candidates = shlex.join(dict.fromkeys([*units, *slowest[:8]]))
    guest.run(
        "systemctl show --no-pager -p Id -p Description -p After -p Before "
        "-p InactiveExitTimestampMonotonic -p ActiveEnterTimestampMonotonic "
        "-p ExecMainStartTimestampMonotonic -p ExecMainExitTimestampMonotonic "
        f"-- {candidates}"
    )
    guest.run("journalctl -b --no-pager -o short-monotonic _PID=1")


def collect_mount_debug(guest):
    cmdline = set(guest.run("cat /proc/cmdline").split())
    require(set(MOUNT_DEBUG_ARGS) <= cmdline, "domu2 did not boot with the requested PID 1 debug options.")
    guest.run(
        "systemctl show --no-pager -p Id -p After -p Before -p ActiveEnterTimestampMonotonic "
        "-p InactiveExitTimestampMonotonic -- var-volatile.mount local-fs-pre.target"
    )
    trace = guest.run(
        r"dmesg | grep -E 'var-volatile\.mount|/var/volatile|Too many messages being logged to kmsg'"
    )
    require("Installed new job var-volatile.mount/start" in trace and "Mounting /var/volatile" in trace,
            "PID 1 mount trace is missing its installation or start event.")
    require("Too many messages being logged to kmsg" not in trace, "PID 1 kmsg was rate-limited.")

    blockers = re.findall(r"var-volatile\.mount: (?:starting|stopping) held back, waiting for: (\S+)", trace)
    dependencies = list(dict.fromkeys(["local-fs-pre.target", *blockers]))
    job_names = "|".join(re.escape(unit) for unit in dependencies)
    dependency_messages = f"({job_names})([/: ]|$)|Preparation for Local File Systems"
    guest.run(f"dmesg | grep -E {shlex.quote(dependency_messages)}")
    # Preserve the surrounding PID 1 messages after the pre-target, including
    # intervening device/console events and the mount's exec transition.
    guest.run(
        r"""dmesg | awk '/systemd\[1\]: Reached target Preparation for Local File Systems/{show=1} """
        r"""show && /systemd\[1\]:/{print} /systemd\[1\]: Mounting \/var\/volatile/{exit}'"""
    )


def collect_mount_ab(guest, arm):
    expected = {f"{MOUNT_BURST_KEY}={MOUNT_BURST_B}"} if arm == "B" else set()
    cmdline = set(guest.run("cat /proc/cmdline").split())
    require(set(MOUNT_DEBUG_ARGS) <= cmdline, "domu2 did not boot with the common PID 1 debug options.")
    environment = guest.run(
        r"tr '\000' '\n' < /proc/1/environ | grep '^SYSTEMD_DEFAULT_MOUNT_RATE_LIMIT_' || :"
    )
    actual = set(re.findall(r"(?m)^SYSTEMD_DEFAULT_MOUNT_RATE_LIMIT_\w+=\S+$", environment))
    require(actual == expected, f"Unexpected PID 1 mount rate limit environment for arm {arm}: {actual}.")

    properties = guest.run(
        "systemctl show --no-pager -p Id -p After -p ActiveEnterTimestampMonotonic "
        "-p InactiveExitTimestampMonotonic -- var-volatile.mount local-fs-pre.target sysinit.target"
    )
    units = {}
    for block in properties.split("\n\n"):
        fields = dict(re.findall(r"(?m)^(Id|ActiveEnterTimestampMonotonic|InactiveExitTimestampMonotonic)=(.+)$", block))
        if "Id" in fields:
            units[fields["Id"]] = fields
    pre_ready = int(units["local-fs-pre.target"]["ActiveEnterTimestampMonotonic"])
    mount_start = int(units["var-volatile.mount"]["InactiveExitTimestampMonotonic"])
    sysinit = int(units["sysinit.target"]["ActiveEnterTimestampMonotonic"])
    require(0 < pre_ready <= mount_start <= sysinit, "Unexpected Guest mount milestone order.")

    trace = guest.run(
        r"dmesg | grep -E 'mount-monitor-dispatch|Installed new job var-volatile\.mount/start|"
        r"var-volatile\.mount:.*(held back|About to execute|finished)|Mounting /var/volatile|"
        r"local-fs-pre\.target/start finished|sysinit\.target/start finished|Too many messages being logged to kmsg'"
    )
    # Xen's console can echo a wrapped copy of the grep command itself.
    records = re.findall(r"(?m)^\[\s*\d+\.\d+\] systemd\[1\]: (.+)$", trace)
    require(any("Installed new job var-volatile.mount/start" in record for record in records)
            and "Mounting /var/volatile..." in records
            and "Too many messages being logged to kmsg, ignoring" not in records,
            "Missing or truncated PID 1 mount trace.")
    return mount_start - pre_ready, sysinit


def report_boot_timing(demo, trial, count, visible, events, route_ready):
    timestamps = [
        visible, events["kernel_start"], events["init_exec"], events["sysinit"],
        events["networkd"], events["carrier"], events["ipv4"], route_ready,
    ]
    phases = (
        "domain_to_kernel", "kernel", "systemd_sysinit", "sysinit_to_networkd",
        "networkd_to_carrier", "carrier_to_ipv4", "ipv4_to_route",
    )
    deltas = [end - start for start, end in zip(timestamps, timestamps[1:])]
    require(all(delta > 0 for delta in deltas), "Unexpected boot milestone timestamp order.")
    times = " ".join(f"{phase}_ns={delta}" for phase, delta in zip(phases, deltas))
    demo.log(f"BOOT_TIMING trial={trial}/{count} {times} total_ns={route_ready - visible}")
```

## 5. Tie the checks together

Check that Xen and VLAN 200 are ready, establish the baseline, restart `domu2`, and verify recovery. Use the dashboard guest boot ID, process IDs and increasing heartbeat count to confirm it stayed active. Compare the accumulated readings and remove the lab IP addresses and guest files.

### `cockpit_checks.py`

```python
"""Run and verify the baseline, guest restart and cleanup."""

import re

from boot_diagnostics import (
    collect_mount_ab,
    collect_mount_debug,
    collect_sysinit_evidence,
    enable_mount_debug,
    observe_recovery,
    report_boot_timing,
)
from fvp_session import require
from guest_console import DOMAINS, verify_domains, verify_vlan
from speed_telemetry import (
    BOOT_ID,
    RECEIVER,
    RECOVERY_SPEEDS,
    RECOVERY_UNIT,
    SENDER,
    SPEEDS,
    dashboard_state,
    install_recovery_service,
    send_telemetry,
    start_dashboard,
    verify_dashboard,
)

def verify_recovery_service(demo, started, previous_boot_id, profile_boot, profile_systemd, debug_mount, arm):
    timing = None
    mount_ab_timing = None

    def observe(console):
        nonlocal timing
        timing = observe_recovery(demo, console, started, profile_boot)

    with demo.guest("domu2", before_login=observe) as guest:
        boot_id = guest.run(BOOT_ID)
        require(re.fullmatch(r"[0-9a-f-]{36}", boot_id) and boot_id != previous_boot_id,
                "domu2 did not report a new Linux boot ID.")
        verify_vlan(demo, "domu2")
        status = guest.run(f"systemctl show -p ActiveState -p SubState -p Result {RECOVERY_UNIT}")
        require({"ActiveState=active", "SubState=exited", "Result=success"} <= set(status.splitlines()),
                "The automatic telemetry service did not finish successfully.")
        require(f"{SENDER}/30" not in guest.run("ip -4 -br addr show dev ethsi1"), "Sender address was not removed.")
        if profile_boot and arm is None:
            guest.run("dmesg | grep -E 'Booting Linux on physical CPU|Initialising Xen virtual ethernet driver|Run /init as init process'")
            guest.run("journalctl -b -u systemd-networkd -o short-monotonic --no-pager | grep -F 'ethsi1:' || :")
        if profile_systemd:
            collect_sysinit_evidence(guest)
        if arm is not None:
            mount_ab_timing = collect_mount_ab(guest, arm)
        elif debug_mount:
            collect_mount_debug(guest)
    return boot_id, timing, mount_ab_timing


def verify_cockpit(demo, recovery_count, profile_boot, profile_systemd, debug_mount, mount_ab):
    require(
        demo.dom0("systemctl is-system-running --wait", timeout=300) == "running",
        "Dom0 did not reach systemd running state.",
    )
    require(demo.dom0("systemctl is-active xendomains") == "active", "xendomains is not active.")
    verify_domains(demo)
    for name in ("domu1", "domu2"):
        verify_vlan(demo, name)

    start_dashboard(demo)
    demo.log("Baseline: send three speed samples before reboot.")
    sender_boot_id = send_telemetry(demo, SPEEDS)
    install_recovery_service(demo, profile_boot, profile_systemd)
    if debug_mount and not mount_ab:
        enable_mount_debug(demo)
    old_id = DOMAINS["domu2"][0]

    with demo.guest("domu1") as guest:
        verify_dashboard(guest, SPEEDS, 1)
        original_dashboard, initial_heartbeat = dashboard_state(guest)
        require(initial_heartbeat > 0, "domu1 heartbeat did not start.")

    for trial in range(1, recovery_count + 1):
        demo.log(f"Recovery trial {trial}/{recovery_count}: begin.")
        arm = None
        if mount_ab:
            arm = "A" if trial % 2 else "B"
            demo.log(f"MOUNT_AB trial={trial}/{recovery_count} arm={arm}")
            enable_mount_debug(demo, arm)
        during = None
        with demo.guest("domu1") as guest:
            current_dashboard, before = dashboard_state(guest)
            require(current_dashboard == original_dashboard, "domu1 dashboard changed before the reboot.")
            demo.log(f"Before reboot: domu1 heartbeat count={before}.")
            started, new_id, domain_visible = demo.reboot_sender(old_id)
            if not profile_boot:
                guest.run("sleep 2")
                same_dashboard, during = dashboard_state(guest)
                require(same_dashboard == original_dashboard and during > before,
                        "domu1 dashboard or heartbeat did not stay active after the reboot request.")
                demo.log(f"After reboot request, before checking domu2 recovery: domu1 heartbeat count={during}.")

        demo.log(f"domu2 Xen domain ID changed from {old_id} to {new_id}.")
        demo.log("Recovery: observe network readiness and the automatic ACKs before logging in to domu2.")
        sender_boot_id, (network_ready, first_ack, boot_events), mount_ab_timing = verify_recovery_service(
            demo, started, sender_boot_id, profile_boot, profile_systemd, debug_mount, arm,
        )
        require(started < domain_visible < network_ready < first_ack, "Unexpected recovery timestamp order.")
        if profile_boot:
            report_boot_timing(demo, trial, recovery_count, domain_visible, boot_events, network_ready)
        elapsed_ns = first_ack - started
        if mount_ab_timing is not None:
            mount_wait_us, guest_sysinit_us = mount_ab_timing
            demo.log(
                f"MOUNT_AB_TIMING trial={trial}/{recovery_count} arm={arm} mount_wait_us={mount_wait_us} "
                f"guest_sysinit_us={guest_sysinit_us} reboot_to_sysinit_ns={boot_events['sysinit'] - started} "
                f"reboot_to_ack_ns={elapsed_ns}"
            )
        demo.log(
            f"RECOVERY_TIMING trial={trial}/{recovery_count} reboot_to_xen_ns={domain_visible - started} "
            f"xen_to_network_ns={network_ready - domain_visible} network_to_ack_ns={first_ack - network_ready} "
            f"total_ns={elapsed_ns}"
        )
        with demo.guest("domu1") as guest:
            verify_dashboard(guest, SPEEDS + RECOVERY_SPEEDS * trial, 1 + len(RECOVERY_SPEEDS) * trial)
            same_dashboard, after = dashboard_state(guest)
            heartbeat_checkpoint = during if during is not None else before
            require(same_dashboard == original_dashboard and after > heartbeat_checkpoint,
                    "domu1 dashboard or heartbeat did not stay active through recovery.")
            demo.log(f"After recovery: same domu1 boot ID and processes; heartbeat count={after}.")

        verify_domains(demo, {**DOMAINS, "domu2": (new_id, *DOMAINS["domu2"][1:])})
        heartbeat_counts = f"{before}->{during}->{after}" if during is not None else f"{before}->{after}"
        demo.log(
            f"TRIAL {trial}/{recovery_count} PASS elapsed_ns={elapsed_ns} "
            f"domu2_id={old_id}->{new_id} domu1_heartbeat={heartbeat_counts}"
        )
        old_id = new_id

    with demo.guest("domu1") as guest:
        guest.run('kill "$receiver_pid" "$heartbeat_pid"')
        guest.run(f"ip -4 address del {RECEIVER}/30 dev ethsi1")
        guest.run('rm -- "$demo_dir/receive.sh" "$demo_dir/display.log" "$demo_dir/listener.log"')
        guest.run('rm -- "$demo_dir/heartbeat.log"')
        guest.run('rmdir "$demo_dir"')
        require(f"{RECEIVER}/30" not in guest.run("ip -4 -br addr show dev ethsi1"), "Receiver address was not removed.")

    verify_domains(demo, {**DOMAINS, "domu2": (new_id, *DOMAINS["domu2"][1:])})
    demo.log("Guest cleanup verified: temporary IP addresses, receiver, heartbeat and guest log files removed.")
```

## 6. Add the command-line entry point

Choose one or more recovery trials and start the FVP. The entry point keeps separate logs for the experiment, guest console and FVP, and cleans up the private images and model process on exit.

### `run_cockpit_demo.py`

```python
"""Run the CFG2 cockpit demo and time automatic telemetry recovery on the DGX FVP."""

import argparse
import os
import signal
import socket
import subprocess
import sys
import tempfile
from datetime import datetime, timezone
from pathlib import Path

import pexpect

from cockpit_checks import verify_cockpit
from fvp_session import (
    PROJECT,
    RUNFVP,
    copy_boot_configuration,
    management_ssh,
    require,
    stop_fvp,
    wait_for_dom0,
)
from guest_console import Demo
from speed_telemetry import SYSTEMD_ANALYZE_BINARY

def run(log_dir, recovery_count, profile_boot, profile_systemd, debug_mount, mount_ab):
    with (
        (log_dir / "demo.log").open("w", buffering=1) as summary,
        (log_dir / "console.log").open("w", buffering=1) as transcript,
        (log_dir / "fvp.log").open("w", buffering=1) as fvp_log,
        tempfile.TemporaryDirectory(prefix="cfg2-cockpit-") as temporary,
    ):
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as reservation:
            reservation.bind(("127.0.0.1", 0))
            ssh_port = reservation.getsockname()[1]
            config = copy_boot_configuration(Path(temporary), ssh_port)
        ssh = management_ssh(ssh_port)
        demo = Demo(ssh, summary, transcript)
        demo.log(f"Evidence: {log_dir}")
        demo.log(f"Starting CFG2 FVP with private disk and flash copies; Dom0 SSH port {ssh_port}.")
        fvp = subprocess.Popen(
            [sys.executable, "-u", RUNFVP, "-t", "none", "--verbose", config],
            cwd=PROJECT, stdin=subprocess.DEVNULL, stdout=fvp_log, stderr=subprocess.STDOUT,
            env={**os.environ, "PYTHONDONTWRITEBYTECODE": "1"}, start_new_session=True,
        )
        dom0_ready = False
        try:
            wait_for_dom0(ssh, fvp)
            dom0_ready = True
            verify_cockpit(demo, recovery_count, profile_boot, profile_systemd, debug_mount, mount_ab)
        finally:
            # Finish cleanup even if the user sends a second interrupt.
            old_signals = {sig: signal.signal(sig, signal.SIG_IGN) for sig in (signal.SIGINT, signal.SIGTERM)}
            try:
                powered_off = stop_fvp(fvp, demo, dom0_ready)
            finally:
                for sig, handler in old_signals.items():
                    signal.signal(sig, handler)
        require(powered_off, "FVP did not complete a normal poweroff.")

    with (log_dir / "demo.log").open("a") as summary:
        result = "PASS: baseline and automatic recovery data matched, first recovery ACK timed, domu1 stayed active, and cleanup completed."
        print(result, file=summary)
        print(result)


def interrupt(_signal, _frame):
    raise KeyboardInterrupt


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--recovery-count", type=int, help="Consecutive validated reboots of domu2 (default: 1, or 6 in A/B mode).")
    parser.add_argument("--profile-boot", action="store_true", help="Time Linux, systemd, and network milestones in domu2.")
    parser.add_argument(
        "--profile-systemd", action="store_true",
        help="Profile domu2 boot and collect sysinit critical-chain, blame, and journal evidence.",
    )
    parser.add_argument(
        "--debug-mount", action="store_true",
        help="Collect PID 1 debug messages for the domu2 /var/volatile mount job.",
    )
    parser.add_argument(
        "--mount-ab", action="store_true",
        help="Alternate the default mount monitor burst and a raised burst in the private domu2.",
    )
    args = parser.parse_args()
    count = args.recovery_count
    if count is None:
        count = 6 if args.mount_ab else 1
    if count < 1:
        parser.error("--recovery-count must be at least 1.")
    if args.mount_ab and count % 2:
        parser.error("--mount-ab needs an even recovery count.")
    if args.profile_systemd and not SYSTEMD_ANALYZE_BINARY.is_file():
        parser.error(f"Cannot find the matching target binary: {SYSTEMD_ANALYZE_BINARY}")
    signal.signal(signal.SIGTERM, interrupt)
    evidence = PROJECT / "evidence"
    evidence.mkdir(exist_ok=True)
    timestamp = datetime.now(timezone.utc).strftime("%Y%m%d-%H%M%SZ")
    log_dir = Path(tempfile.mkdtemp(prefix=f"cfg2-cockpit-{timestamp}-", dir=evidence))
    try:
        profile_boot = args.profile_boot or args.profile_systemd or args.debug_mount or args.mount_ab
        run(log_dir, count, profile_boot, args.profile_systemd, args.debug_mount, args.mount_ab)
    except KeyboardInterrupt:
        message = "INTERRUPTED: cockpit demo cancelled."
        status = 130
    except (OSError, ValueError, KeyError, RuntimeError, subprocess.SubprocessError, pexpect.ExceptionPexpect) as error:
        message = f"FAIL: {error}"
        status = 1
    else:
        return 0
    with (log_dir / "demo.log").open("a") as summary:
        print(message, file=summary)
    print(f"{message}\nEvidence: {log_dir}", file=sys.stderr)
    return status

if __name__ == "__main__":
    sys.exit(main())
```

## 7. Run and verify the demo

From the directory containing the six files, check the Python syntax and the command-line options, then run one baseline exchange and one recovery trial.

```sh
"$demo_python" -m compileall -q fvp_session.py guest_console.py speed_telemetry.py boot_diagnostics.py cockpit_checks.py run_cockpit_demo.py
"$demo_python" run_cockpit_demo.py --help
"$demo_python" run_cockpit_demo.py
```

The run prints its evidence directory under `$ZENA_FVP_PROJECT/evidence/`. Use these pass criteria in its `demo.log`.

| Check | Expected evidence |
|---|---|
| Initial exchange | `domu2` sends **0, 42, and 63 km/h**, `domu1` logs them in order, and the sender receives `ACK samples=3`. |
| Recovery | Xen reports a new `domu2` domain ID. The guest boots and automatically sends **18, 35, and 51 km/h** with one `ACK samples=1` per reading. |
| Dashboard continuity | `domu1` retains its boot ID and the same listener and heartbeat processes. Its heartbeat count increases. |
| Timing and cleanup | `RECOVERY_TIMING` records the elapsed intervals and `TRIAL 1/1 PASS` confirms the trial. The final `PASS` follows normal FVP shutdown and removal of the private copies. |

If a check fails, read `demo.log` for the current step, `console.log` for the original guest output, and `fvp.log` for model startup and shutdown. If Dom0 answers SSH before the guests are available, check `xendomains` and the guest startup output. If the dashboard receives no data, look for the two VLAN 200 port checks and the `ethsi1` routes. Ctrl+c stops the run and lets the cleanup handler shut down the private FVP.

**DGX reference run, 14 December 2026.** The six files extracted from this chapter passed the default run. They verified the initial three speeds and `ACK samples=3`, followed by all three automatic recovery ACKs. The dashboard kept the same boot ID and processes. Its heartbeat count progressed from 22 before restart to 28 during the recovery check and 47 after recovery. DGX observed the first recovery ACK after 139.472 seconds. The FVP exited with status `0` and the private image directory was removed. [DGX recovery log extracts](6_dgx_reference_results.md#cockpit-recovery-on-dgx)

**VERFITY — boot-time recovery for the C sender.** For the optional extension using the main path's C `speed-ack` application, the operator verified the private `domu2` initramfs backup and staged a matching executable. An automatic exchange and ACK after reboot remain to be captured for that C version.
<!-- VERIFY: Boot with the C application and service in the private initramfs and capture the automatic ACK. -->

## Explore recovery and boot timing

Once the default run passes, select one exercise at a time. Each command starts a separate FVP run and writes a new evidence directory.

<!-- VERIFY: Rerun the advanced flags end to end with the split Python files. The original harness covered these modes. -->
**VERFITY — advanced modes with the six-file runner.** The original DGX harness ran the profiling and A/B exercises. The six-file version was tested end to end with the default single-restart run. Its other modes require separate results.

| Exercise | Arguments to `run_cockpit_demo.py` | What to inspect |
|---|---|---|
| Repeat recovery | `--recovery-count 5` | Five `TRIAL ... PASS` entries and the elapsed times in `RECOVERY_TIMING`. |
| Split recovery into boot phases | `--profile-boot --recovery-count 3` | `BOOT_EVENT` and `BOOT_TIMING` for Linux startup, systemd initialization and network readiness. |
| Find the systemd critical chain | `--profile-systemd --recovery-count 3` | `critical-chain`, `blame`, unit timestamps and the PID 1 journal. This mode needs the matching target `systemd-analyze` at the path in `speed_telemetry.py`. |
| Inspect the mount job | `--debug-mount --recovery-count 2` | PID 1 debug records showing job dependencies, the mount monitor and the start of `var-volatile.mount`. |
| Compare mount settings | `--mount-ab --recovery-count 6` | Three alternating A/B pairs in `MOUNT_AB_TIMING`. Compare the Guest mount delay, DGX time to `sysinit.target`, and DGX time to first ACK. |

The [DGX reference results](6_dgx_reference_results.md#additional-recovery-experiments) summarize the earlier boot timing and A/B experiments. Use the same events to compare runs and record the timing from your own FVP.
