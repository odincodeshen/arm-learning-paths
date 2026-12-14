---
title: Verify the speed exchange and manual guest recovery
weight: 5
layout: learningpathall
draft: true
---

## Prepare terminals A and B on the build host

Open two Bash shells on the same Linux build host. Use the shell from the [deployment step](3_deploy_to_guests.md) as **terminal A**. It already has the `lab` variable set. Open a second shell on that host as **terminal B**.

`speed-ack` is the AArch64 executable you built from `speed-ack.c` and copied to both guests. The [build chapter](2_build_speed_app.md) includes the full C source and describes its two modes. Terminal A runs the executable in `receive` mode in `domu1`, and terminal B runs it in `send` mode in `domu2`.

## Configure the guest data network

Set the following values once in terminal A. Use two unused addresses in a subnet allocated to your isolated FVP lab. These addresses go on the guest data interface `ethsi1` on VLAN 200. The SSH aliases keep using the management addresses discovered on `eth0` during deployment. [RFC 1918, private address space](https://www.rfc-editor.org/rfc/rfc1918.html#section-3)

**VERFITY — example subnet.** This block uses an editable private subnet example. The operator tested the same interface and TCP port on the isolated DGX lab using `192.0.2.1/30` and `192.0.2.2/30`. There is no operator run with the example `10.203.0.0/30` subnet.
<!-- VERIFY: Check both ethsi1 routes and a full ACK exchange with the example RFC 1918 subnet. -->

```sh
domu1_data_ip=10.203.0.1
domu2_data_ip=10.203.0.2
data_prefix=30
speed_port=42000
```

Print the assignments and paste the output into terminal B. Save the same assignments for terminal C during manual recovery. The printed `lab` and `build_dir` values are the actual paths on your host.

```sh
printf 'lab=%q\nbuild_dir=%q\ndomu1_data_ip=%q\ndomu2_data_ip=%q\ndata_prefix=%q\nspeed_port=%q\n' \
    "$lab" "$build_dir" "$domu1_data_ip" "$domu2_data_ip" "$data_prefix" "$speed_port"
```

In terminal A, add the test addresses through the SSH aliases. If an address is already configured, use only the route check for that guest. Both routes should show `dev ethsi1` and the guest's own test IP as the source.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu1 \
    "ip -4 addr add '$domu1_data_ip/$data_prefix' dev ethsi1 && ip -4 route get '$domu2_data_ip'"

ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "ip -4 addr add '$domu2_data_ip/$data_prefix' dev ethsi1 && ip -4 route get '$domu1_data_ip'"
```

## Run the receiver in terminal A and the sender in terminal B

```text
Terminal A on DGX ── SSH via Dom0 ──► domu1 receiver
Terminal B on DGX ── SSH via Dom0 ──► domu2 sender

domu2 ──── 0, 42, 63 km/h ────► domu1
domu2 ◄──── ACK samples=3 ───── domu1
       TCP over ethsi1, VLAN 200
```

In **terminal A**, start the receiver in `domu1`. The host shell expands `domu1_data_ip` and `speed_port` for the listener. The backslash in `\$HOME` leaves the home directory expansion to the guest shell. Leave terminal A open when it prints `READY`.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu1 \
    "cd \"\$HOME/zena-speed-ack\" && exec ./speed-ack receive '$domu1_data_ip' '$speed_port'"
printf 'domu1 exit=%s\n' "$?"
```

In **terminal B**, verify the sender file and its checksum in `domu2`.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    'cd "$HOME/zena-speed-ack" && sha256sum -c speed-ack.sha256 && test -x speed-ack'
```

After the sender check passes and terminal A shows `READY`, run the sender from terminal B. It uses `domu1_data_ip` and `speed_port` as the destination. The sender opens one TCP connection, sends three speed samples, and waits for the application's ACK. The receiver verifies the sequence, prints the readings, sends one ACK, and ends automatically after the exchange.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "cd \"\$HOME/zena-speed-ack\" && exec ./speed-ack send '$domu1_data_ip' '$speed_port'"
printf 'domu2 exit=%s\n' "$?"
```

Put automated command deadlines on the build host. The reference guest image did not include the standalone `timeout` command.

### What the test exercises on Xen

The C application can exchange the same TCP messages between ordinary Linux hosts. On Zena FVP, this step verifies that the same binary runs in two independent Linux guests on the modeled Primary Compute and that the configured virtual interfaces and VLAN forward their traffic. Xen allocates virtual CPUs and memory to each guest, and each guest boots its own Linux kernel. Dom0 manages the guests and hosts the Open vSwitch forwarding path in this configuration. The [manual reboot check](#verify-a-guest-reboot-manually) uses these separate guest lifecycles to reboot `domu2` while monitoring `domu1`. [Arm Zena CSS virtualization architecture](https://arm-zena-css.docs.arm.com/en/v2.2.1/overview.html#virtualization-architecture) · [Xen guest networking](https://handbook.xenproject.org/users/networking.html)

## Verify the reply and process status

The `printf` in each terminal runs immediately after SSH returns and records its exit status. Expect status `0` from both commands. The manual DGX run used `192.0.2.1/30` and `192.0.2.2/30` on its isolated test network and produced these lines in terminal A.

```output
READY
Dashboard: speed = 0 km/h
Dashboard: speed = 42 km/h
Dashboard: speed = 63 km/h
```

Terminal B returned the application ACK and sender exit status.

```output
ACK samples=3
domu2 exit=0
```

The operator confirmed that the terminal A command ended automatically. The three readings and ACK passed the manual functional check. The later dashboard baseline recorded exit status 0 from both programs.

**VERFITY — first baseline receiver exit status.** The original manual baseline transcript did not capture the numeric exit status for terminal A.
<!-- VERIFY: Capture the exit status from the baseline receiver immediately after SSH returns. -->

Record the FVP and image versions, compiler version, binary checksum, target addresses, and both outputs. Keep `speed-ack.c`, `speed-ack`, `speed-ack.sha256`, and the test record together so you can reproduce the FVP result.

| Symptom | What to check |
|---|---|
| Guest login fails | Check `xl list`, the guest management IP, and SSH authorization. |
| `cd` reports a missing deployment directory | Repeat the [binary and checksum transfer](3_deploy_to_guests.md) for the affected guest. Verify its checksum before restarting the program. |
| `Exec format error` | Check `uname -m` on the guest and the ELF machine on the build host. |
| `Address already in use` | Stop any earlier receiver, or choose a free TCP port and use it at both ends. |
| Sender cannot connect | Confirm that the receiver printed `READY`, its bind IP is on the test interface, and both test routes use the expected interface. |
| Output differs from the pass criteria | Keep both terminal outputs. Recheck the deployed checksum and rerun with a fresh receiver. |

## Verify a guest reboot manually

After the baseline exchange, keep the private FVP running. In this check, terminal A monitors a heartbeat in `domu1`, terminal B requests the reboot and runs the sender, and a third build-host shell, **terminal C**, runs a new receiver. Paste the same `lab` and network assignments into C.

### Record the baseline and start the heartbeat

In **terminal B**, capture the Xen domain IDs and the Linux boot ID of each guest.

```sh
ssh -F "$lab/ssh_config" zena-lab-dom0 'xl list'
for guest in domu1 domu2; do
    ssh -F "$lab/ssh_config" "zena-lab-$guest" \
        'hostname && cat /proc/sys/kernel/random/boot_id'
done
```

In **terminal A**, start a foreground heartbeat inside `domu1`. Keep this session open through the reboot and the next speed exchange. Use the sequence number, PID, and boot ID to compare the process before and after the reboot.

```sh
ssh -t -F "$lab/ssh_config" zena-lab-domu1 '
    guest=$(hostname)
    boot_id=$(cat /proc/sys/kernel/random/boot_id) || exit 1
    count=0
    trap "exit 0" HUP INT TERM

    while :; do
        count=$((count + 1))
        printf "HEARTBEAT seq=%s guest=%s pid=%s boot_id=%s utc=%s\n" \
            "$count" "$guest" "$$" "$boot_id" "$(date -u +%FT%TZ)"
        sleep 2
    done
'
```

### Reboot `domu2` and restore the sender

In **terminal B**, ask Dom0 to reboot `domu2`. The initial domain list may still show the old ID while the reboot proceeds. Compare the new Linux boot ID with the baseline after the guest responds.

```sh
ssh -F "$lab/ssh_config" zena-lab-dom0 'xl reboot domu2'
printf 'xl reboot exit=%s\n' "$?"
ssh -F "$lab/ssh_config" zena-lab-dom0 'xl list'
```

Check the domain list again if it still shows the old ID. A new Xen domain ID shows that Xen recreated the domain. Check the guest boot ID and management interface to determine whether Linux is ready.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    'hostname && cat /proc/sys/kernel/random/boot_id && ip -4 -o addr show scope global'
```

The operator hit an SSH banner timeout on the first attempt. If that happens, attach to the guest console from the host via Dom0.

```sh
ssh -t -F "$lab/ssh_config" zena-lab-dom0 "xl console -e '^g' domu2"
```

Wait for the guest login and run these commands **inside `domu2`**.

```sh
hostname
cat /proc/sys/kernel/random/boot_id
ip -4 -o addr show scope global
systemctl is-active sshd.socket || systemctl is-active sshd.service
```

Confirm that the boot ID changed, read the current `eth0` IPv4 address, and wait for SSH to report `active`. Press **Ctrl+g** to return to the host shell when you attached through SSH. The DGX run kept the same management address. If your guest received a new address, use it in the `zena-lab-domu2` entry in [the lab SSH configuration](3_deploy_to_guests.md#copy-the-application-through-dom0).

In **terminal B** on the host, re-add the test address only if it is absent from `ethsi1`. In the DGX run, the test IP was gone after reboot, while the image's existing `ethsi1` address was still present. Run the route check after restoring the test IP.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "ip -4 addr add '$domu2_data_ip/$data_prefix' dev ethsi1"
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "ip -4 route get '$domu1_data_ip'"
```

Verify the sender with the [baseline file check](#run-the-receiver-in-terminal-a-and-the-sender-in-terminal-b). In the DGX walkthrough the deployment directory was gone after reboot. The dashboard follow-up confirmed that the recreated directory was on `rootfs` (`/ rootfs rootfs` from `findmnt`). The runtime copy lived on the guest's RAM-backed root. Use the same build from the host to restore it. [Linux kernel documentation on rootfs and initramfs](https://www.kernel.org/doc/html/latest/filesystems/ramfs-rootfs-initramfs.html)

```sh
(
    set -e
    cd "$build_dir"
    sha256sum -c speed-ack.sha256
    ssh -F "$lab/ssh_config" zena-lab-domu2 'mkdir -p "$HOME/zena-speed-ack"'
    scp -F "$lab/ssh_config" speed-ack speed-ack.sha256 zena-lab-domu2:zena-speed-ack/
    ssh -F "$lab/ssh_config" zena-lab-domu2 \
        'cd "$HOME/zena-speed-ack" && sha256sum -c speed-ack.sha256 && chmod u+x speed-ack && test -x speed-ack'
)
```

The DGX operator got `speed-ack: OK` on the host and in `domu2`. The route to `domu1` used `dev ethsi1` with the restored test address as its source.

### Repeat the exchange and compare the results

Start a new receiver from **terminal C**. Terminal A is reserved for the original heartbeat.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu1 \
    "cd \"\$HOME/zena-speed-ack\" && sha256sum -c speed-ack.sha256 && exec ./speed-ack receive '$domu1_data_ip' '$speed_port'"
printf 'domu1 receiver exit=%s\n' "$?"
```

After C prints `READY`, start the sender from **terminal B** on the host. The manual run also used the Xen console to run this same sender in `domu2`. The dashboard follow-up confirmed that SSH worked for the recovered exchange.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "cd \"\$HOME/zena-speed-ack\" && exec ./speed-ack send '$domu1_data_ip' '$speed_port'"
printf 'domu2 sender exit=%s\n' "$?"
```

Capture the three readings in C, the ACK in B, and both exit statuses. In A, confirm the heartbeat still has the same PID and boot ID with a higher sequence number. After saving the results, press **Ctrl+C** in A to stop the heartbeat.

The DGX manual run passed after the operator restored the test address and redeployed the sender in `domu2`.

| Check | DGX manual result |
|---|---|
| `domu2` rebooted | Dom0 returned `xl reboot exit=0`. The domain ID changed from `2` to `3`, and the Linux boot ID changed. |
| `domu1` heartbeat continued | PID `862` and the Linux boot ID matched the baseline. The observed sequence reached `1281` after the recovered exchange. |
| Vehicle speed and ACK recovered | C displayed `0`, `42`, and `63 km/h` in order. B printed `ACK samples=3`. Both programs returned `0`. |

Terminal C, receiver:

```output
Dashboard: speed = 0 km/h
Dashboard: speed = 42 km/h
Dashboard: speed = 63 km/h
domu1 receiver exit=0
```

Terminal B, sender:

```output
ACK samples=3
domu2 sender exit=0
```

The guest UTC clock stepped backward during the run. Heartbeat continuity was checked using the sequence, PID, and Linux boot ID. [DGX manual recovery results](6_dgx_reference_results.md#manual-guest-recovery-on-dgx)

## Clean up the lab

To reuse the running FVP for the [optional Web dashboard](5_web_cockpit_dashboard.md), run that exercise before cleaning up.

**VERFITY — manual cleanup.** The separate DGX deployment run recorded cleanup and a successful private FVP shutdown. The operator's manual reboot walkthrough ends at the recovered exchange.
<!-- VERIFY: Record guest cleanup and FVP launcher exit after cleanup in the manual walkthrough. -->

When finished, stop any waiting receiver. In each guest, remove `speed-ack` and `speed-ack.sha256` from the lab directory. From terminal A, use the following commands for the test addresses you added during setup.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu1 \
    "ip -4 addr del '$domu1_data_ip/$data_prefix' dev ethsi1"

ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "ip -4 addr del '$domu2_data_ip/$data_prefix' dev ethsi1"
```

For the private instance you started, run `systemctl poweroff` from the Dom0 console. Confirm that the model exits in the tmux launcher window before discarding this run's writable copies. If you retain a guest image, remove the temporary key's line from that guest's `authorized_keys`. Remove the temporary SSH key and configuration from the build host after collecting the logs.

The Learning Path is complete when you have verified the baseline exchange, rebooted `domu2` from Dom0, observed the original `domu1` heartbeat, and recovered the three speed readings and ACK. Compare your outputs with the [DGX reference results](6_dgx_reference_results.md).

## Optional Web dashboard exercise

- [Visualize manual guest reboot recovery on a Web dashboard](5_web_cockpit_dashboard.md). Follow the speed, ACK, and heartbeat before, during, and after the reboot.

## Advanced topics

- [Start recovery at guest boot with initramfs and systemd](7_rebuild_cockpit_demo.md#3-build-the-speed-exchange-and-recovery-service). The reference shell workload demonstrates how to package the sender, test address setup, and start it as a boot service.
- [Rebuild and run the one-command cockpit demo](7_rebuild_cockpit_demo.md). The six-file Python runner automates FVP startup, guest checks, the exchange, reboot, and cleanup.
- [Investigate recovery timing and mount behavior](7_rebuild_cockpit_demo.md#explore-recovery-and-boot-timing). Follow the boot milestones, systemd critical chain, and mount A/B exercises.
