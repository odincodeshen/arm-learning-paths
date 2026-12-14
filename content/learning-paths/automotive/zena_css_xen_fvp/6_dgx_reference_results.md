---
title: Compare your results with the DGX reference run
weight: 7
layout: learningpathall
draft: true
hide_from_navpane: true
---

## AArch64 application on DGX

The 14 December 2026 run used DGX Spark, Arm Zena CSS v2.2.1 RD-Aspen CFG2 Virtualization and Xen 4.21.0. GCC 15.2.0 on the Arm64 host built a static AArch64 executable. Both guests reported `aarch64` and accepted the same SHA-256 checksum. These results apply to the tested configuration.

| Check | DGX observation |
|---|---|
| Transfer | `scp` through Dom0 succeeded for both guests. The checksum check printed `speed-ack: OK` in each guest. |
| Dashboard | `domu1` printed the ready marker and displayed 0, 42, and 63 km/h in order. |
| Sender | `domu2` received `ACK samples=3`. Both commands exited with status 0. |
| Cleanup | The temporary guest files and addresses were removed. The private FVP shut down with status 0. |

The receiver and sender produced these outputs.

```output
READY
Dashboard: speed = 0 km/h
Dashboard: speed = 42 km/h
Dashboard: speed = 63 km/h
```

```output
ACK samples=3
```

Selected lines from the application's deployment log preserve their original line numbers.

```output
 80  speed-ack: OK
 81  DEPLOY PASS: domu1 binary verified and executable via SSH ProxyJump.
   …
 88  speed-ack: OK
 89  DEPLOY PASS: domu2 binary verified and executable via SSH ProxyJump.
   …
 99  WORKLOAD PASS: three ordered speed readings, ACK samples=3, receiver exit=0, sender exit=0.
   …
107  Guest cleanup PASS: temporary application files and test addresses removed.
108  [Dom0] $ systemctl poweroff
109  FVP launcher exited after poweroff (status 0).
110  Original image size and mtime checks passed.
```

## Manual guest recovery on DGX

On the same DGX setup, Dom0 ran `xl reboot domu2` successfully. The Xen domain ID changed from `2` to `3` and the Linux boot ID changed. The original `domu1` heartbeat remained active with the same Linux boot ID and PID `862`. The observed heartbeat sequence reached `1281` after the recovered exchange.

After restoring the temporary test IP and sender binary in `domu2`, the operator started the sender. The new receiver in `domu1` displayed `0`, `42`, and `63 km/h` in order. The sender returned `ACK samples=3`, and both programs exited with status `0`. [Manual recovery procedure](4_verify_speed_exchange.md#verify-a-guest-reboot-manually)

## Cockpit recovery on DGX

The six Python files extracted from the optional cockpit chapter passed one default run on the same DGX hardware. The first ACK after Dom0 requested the reboot arrived after **139.472 seconds** on the DGX host clock. The dashboard heartbeat count increased from **22** before the reboot to **28** during the recovery check and **47** afterward. The dashboard's Linux boot ID and process IDs matched at all three checkpoints.

The excerpts below preserve the line numbers from the original cockpit `demo.log`. Local workspace paths and Linux boot identifiers are represented by placeholders. Reading the trace in order shows the baseline, the boot transition, and cleanup.

### Start the model and verify the baseline

```output
  1  Evidence: [run directory]
  2  Starting CFG2 FVP with private disk and flash copies; Dom0 SSH port 34073.
  3  [Dom0] $ systemctl is-system-running --wait
  4  running
  5  [Dom0] $ systemctl is-active xendomains
  6  active
  7  [Dom0] $ xl list
  8  Name                                        ID   Mem VCPUs	State	Time(s)
  9  Domain-0                                     0  1024     1     r-----       3.7
 10  domu1                                        1  1024     2     -b----       5.6
 11  domu2                                        2  1024     1     r-----       5.0
 12  [Dom0] $ ovs-vsctl --columns=name,tag find Port name=domu1.ethsi1
 13  name                : domu1.ethsi1
 14  tag                 : 200
 15  [Dom0] $ ovs-vsctl --columns=name,tag find Port name=domu2.ethsi1
 16  name                : domu2.ethsi1
 17  tag                 : 200
   …
 27  [domu1] $ cat "$demo_dir/receive.sh"
 28  display_log=$1
 29  count=0
 30  while IFS= read -r speed; do
 31      case "$speed" in
 32          ''|*[!0-9]*) exit 1 ;;
 33      esac
 34      printf 'Dashboard: speed = %s km/h\n' "$speed" >> "$display_log"
 35      count=$((count + 1))
 36  done
 37  printf 'ACK samples=%s\n' "$count"
 38  [domu1] $ systemd-socket-activate -l 192.0.2.1:42000 --inetd -a \
 39  [1] 440
 40  [domu1] $ receiver_pid=$!
 41  [domu1] $ cat "$demo_dir/listener.log"
 42  Listening on 192.0.2.1:42000 as 3.
 43  [domu1] $ (
 44  [2] 442
 45  [domu1] $ heartbeat_pid=$!
   …
 51  [domu2 initial boot ID]
 52  [domu2] $ ip -4 address add 192.0.2.2/30 dev ethsi1
 53  [domu2] $ ip -4 route get 192.0.2.1
 54  192.0.2.1 dev ethsi1 src 192.0.2.2 uid 0 
 55      cache
 56  [domu2] $ sent_log=$(mktemp)
 57  [domu2] $ for speed in 0 42 63; do
 58  ACK samples=3
 59  [domu2] $ cat "$sent_log"
 60  0
 61  42
 62  63
 63  [domu2] $ ip -4 address del 192.0.2.2/30 dev ethsi1
 64  [domu2] $ rm -- "$sent_log"
 65  [domu2] $ ip -4 -br addr show dev ethsi1
 66  ethsi1           UP             192.168.1.3/24
 67  [Dom0] $ set -e; initramfs=/usr/share/doms/domu2.cpio.gz; test -f "$initramfs"; cat >> "$initramfs"; tail -c 700 "$initramfs" | sha256sum
 68  39d041edca24020c9f4e76ea950e03cd1ca5b236f65b55309c8a63d1f57e727c  -
 69  Installed zena-recovery-telemetry.service into the private domu2 initramfs (700 bytes).
   …
 73  [domu1] $ cat "$demo_dir/listener.log"
 74  Listening on 192.0.2.1:42000 as 3.
 75  Communication attempt on fd 3.
 76  Connection from 192.0.2.2:48536 to 192.0.2.1:42000
 77  Spawned /bin/sh (/bin/sh [lab path]/receive.sh [lab path]/display.log) as PID 450.
 78  Execing /bin/sh (/bin/sh [lab path]/receive.sh [lab path]/display.log)
 79  Child 450 died with code 0
 80  [domu1] $ cat "$demo_dir/display.log"
 81  Dashboard: speed = 0 km/h
 82  Dashboard: speed = 42 km/h
 83  Dashboard: speed = 63 km/h
```

### Follow the guest reboot and the recovery ACKs

```output
 95  [domu1] $ kill -0 "$receiver_pid" "$heartbeat_pid"
 96  [domu1] $ cat /proc/sys/kernel/random/boot_id
 97  [domu1 boot ID]
 98  [domu1] $ printf "listener_pid=%s heartbeat_pid=%s
 99  listener_pid=440 heartbeat_pid=442
100  [domu1] $ wc -l < "$demo_dir/heartbeat.log"
101  22
102  Before reboot: domu1 heartbeat count=22.
103  [Dom0] $ xl reboot domu2
104  ZENA_DOM0_REBOOT_REQUEST DGX monotonic_ns=1199351683261886
105  ZENA_XEN_DOMAIN_VISIBLE domain_id=3 DGX monotonic_ns=1199382746348501
106  [domu1] $ sleep 2
107  [domu1] $ kill -0 "$receiver_pid" "$heartbeat_pid"
108  [domu1] $ cat /proc/sys/kernel/random/boot_id
109  [domu1 boot ID]
110  [domu1] $ printf "listener_pid=%s heartbeat_pid=%s
111  listener_pid=440 heartbeat_pid=442
112  [domu1] $ wc -l < "$demo_dir/heartbeat.log"
113  28
114  After reboot request, before checking domu2 recovery: domu1 heartbeat count=28.
115  domu2 Xen domain ID changed from 2 to 3.
116  Recovery: observe network readiness and the automatic ACKs before logging in to domu2.
117  [Dom0] $ xl console -e '^g' domu2
118  ZENA_GUEST_NETWORK_READY interface=ethsi1 ipv4=192.0.2.2/30 DGX monotonic_ns=1199488391650180
119  Automatic ACK: speed=18 km/h, samples=1, DGX monotonic_ns=1199491155649442.
120  Reboot to first recovery ACK (DGX wall time): 139.472 s.
121  Automatic ACK: speed=35 km/h, samples=1, DGX monotonic_ns=1199491155786818.
122  Automatic ACK: speed=51 km/h, samples=1, DGX monotonic_ns=1199491155813234.
123  [domu2] $ hostname
124  domu2
125  [domu2] $ cat /proc/sys/kernel/random/boot_id
126  [domu2 recovery boot ID]
   …
132  Result=success
133  ActiveState=active
134  SubState=exited
   …
164  Dashboard: speed = 0 km/h
165  Dashboard: speed = 42 km/h
166  Dashboard: speed = 63 km/h
167  Dashboard: speed = 18 km/h
168  Dashboard: speed = 35 km/h
169  Dashboard: speed = 51 km/h
170  [domu1] $ kill -0 "$receiver_pid" "$heartbeat_pid"
171  [domu1] $ cat /proc/sys/kernel/random/boot_id
172  [domu1 boot ID]
173  [domu1] $ printf "listener_pid=%s heartbeat_pid=%s
174  listener_pid=440 heartbeat_pid=442
175  [domu1] $ wc -l < "$demo_dir/heartbeat.log"
176  47
177  After recovery: same domu1 boot ID and processes; heartbeat count=47.
178  [Dom0] $ xl list
179  Name                                        ID   Mem VCPUs	State	Time(s)
180  Domain-0                                     0  1024     1     r-----       5.3
181  domu1                                        1  1024     2     -b----       5.8
182  domu2                                        3  1024     1     -b----       5.6
183  TRIAL 1/1 PASS elapsed_ns=139472387556 domu2_id=2->3 domu1_heartbeat=22->28->47
```

### Confirm cleanup

```output
184  [Dom0] $ xl console -e '^g' domu1
185  [domu1] $ hostname
186  domu1
187  [domu1] $ kill "$receiver_pid" "$heartbeat_pid"
188  [domu1] $ ip -4 address del 192.0.2.1/30 dev ethsi1
189  [domu1] $ rm -- "$demo_dir/receive.sh" "$demo_dir/display.log" "$demo_dir/listener.log"
190  rm -- "$demo_dir/receive.sh" "$demo_dir/display.log" "$demo_dir/lisstener.log"
191  [domu1] $ rm -- "$demo_dir/heartbeat.log"
192  [domu1] $ rmdir "$demo_dir"
193  [domu1] $ ip -4 -br addr show dev ethsi1
194  ethsi1           UP             192.168.1.2/24
195  [Dom0] $ xl list
196  Name                                        ID   Mem VCPUs	State	Time(s)
197  Domain-0                                     0  1024     1     r-----       5.4
198  domu1                                        1  1024     2     -b----       5.9
199  domu2                                        3  1024     1     -b----       5.6
200  Guest cleanup verified: temporary IP addresses, receiver, heartbeat and guest log files removed.
201  [Dom0] $ systemctl poweroff
202  FVP launcher exited after poweroff (status 0).
203  PASS: baseline and automatic recovery data matched, first recovery ACK timed, domu1 stayed active, and cleanup completed.
```

## Additional recovery experiments

Separate DGX runs with the original harness checked the repeatability and timing of the same workflow.

- Five consecutive reboots passed. The mean time from the reboot request to the first recovery ACK was **137.311 seconds** on the DGX host clock.
- In a separate three-run boot analysis, the time from a new Xen domain ID to IPv4 route readiness averaged **102.435 seconds**. The `/init` to `sysinit.target` segment was the largest at **50.367 seconds** on the DGX observation clock.
- In six alternating A/B runs, increasing the mount-monitor burst setting reduced mean mount wait from **444.964 to 2.566 milliseconds** on the guest clock. All six runs passed the functional checks. The mean first recovery ACK was **0.362 seconds** earlier on the DGX clock, with one B run later than its paired A run. The sample gives limited evidence about end-to-end improvement.

Use these timings to interpret FVP events and compare like-for-like runs on the same host. Measure again on your target before making a timing claim. [Arm FVP measurement scope](https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#fvp)
