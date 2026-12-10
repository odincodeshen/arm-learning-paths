---
title: Measure and profile VIO on the RDK X5
description: Measure a real-time VIO replay baseline and use perf to identify feature tracking as the CPU bottleneck on the RDK X5.
weight: 6

layout: "learningpathall"
---

## Overview

In this section, you will measure the performance cost of the VIO node on the Arm Cortex-A CPU, and identify which operation consumes the most CPU time.
Before you begin, use the same CPU governor for the baseline and tuning runs so you can compare how changes to the VIO workload affect performance. 

On the **RDK X5**, save the current CPU governor to `vio_governor.txt` so you can restore it after profiling. Then, select the `performance` governor, which requests the highests allowed CPU frequency.

```bash
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor | tee ~/vio_governor.txt
echo performance | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
```

## Measure the VIO node

On the **RDK X5**, press `Ctrl+C` in each terminal still running the VIO node, `ros2 bag play`, or `foxglove_bridge`. If you already cleaned up at the end of page 4 and playback finished, you can skip this step.

Save the script below to start a fresh replay. It waits 20 seconds after playback starts, then samples CPU and memory use for 100 seconds. It records poses in `vio_out` and writes the node's log to `vio.log` in the run directory.

```bash
cat > ~/vio_measure.sh <<'EOF'
#!/usr/bin/env bash
# Usage: [BAG=<bag>] [CFG=<estimator_config.yaml>] vio_measure.sh <out_dir>
# Background jobs of a non-interactive shell ignore SIGINT, so each ROS process is bounded with timeout.
OUT=$1; mkdir -p "$OUT"
BAG=${BAG:-$HOME/lp2-tumvi/room1_512_vertical}
CFG=${CFG:-$HOME/lp2-tumvi/config/tumvi_512/estimator_config.yaml}
source "$HOME/vims-replay/setup.bash" >/dev/null || exit 1
timeout -s INT -k 10s 175 ros2 launch drobotics_vio subscribe.launch.py config_path:=$CFG \
  auto_gen_config:=False downsample_cameras_already:=False base_to_imu_tf_required:=False \
  use_sim_time:=True > "$OUT/vio.log" 2>&1 &
sleep 8
timeout -s INT -k 10s 165 ros2 bag record -s sqlite3 -o "$OUT/vio_out" /drobotics_vio/poseimu > "$OUT/record.log" 2>&1 &
sleep 2
timeout -s INT -k 10s 160 ros2 bag play "$BAG" --clock > "$OUT/play.log" 2>&1 &
sleep 20
VIO=$(sed -nE 's/.*\[drobotics_vio_node-[0-9]+\]: process started with pid \[([0-9]+)\].*/\1/p' "$OUT/vio.log")
if ! [[ "$VIO" =~ ^[0-9]+$ ]]; then
  printf 'Could not read the VIO PID from %s\n' "$OUT/vio.log" >&2
  exit 1
fi
for i in $(seq 1 100); do echo "$i $(awk '/^Pss:/{print $2}' /proc/$VIO/smaps_rollup)"; sleep 1; done > "$OUT/pss.txt" &
for i in $(seq 1 20); do timeout 3 hrut_somstatus 2>/dev/null | awk '/bpu0:/{print $NF}'; sleep 2; done > "$OUT/bpu.txt" &
LC_ALL=C pidstat -h -H -u -r -p "$VIO" 1 100 > "$OUT/pidstat.txt"
wait
echo "== $(cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor), $(cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq) kHz"
awk '$1 ~ /^[0-9]+$/ && NF>=15 {c+=$8; r+=$13; n++}
     END {if (n) printf "VIO CPU=%.1f%% RSS=%.1f MiB\n", c/n, r/n/1024; else exit 1}' "$OUT/pidstat.txt"
awk '{s+=$2; n++} END {printf "VIO PSS=%.1f MiB\n", s/n/1024}' "$OUT/pss.txt"
awk '{s+=$1; n++} END {printf "BPU=%.1f%%\n", s/n}' "$OUT/bpu.txt"
grep -oE '\[TIME\]: [0-9.]+ms total' "$OUT/vio.log" | grep -oE '[0-9.]+' | tail -n +20 | sort -n |
  awk '{a[NR]=$1; s+=$1} END {printf "frame time: mean=%.1f ms p50=%.1f ms p95=%.1f ms\n", s/NR, a[int(NR*0.5)], a[int(NR*0.95)]}'
EOF
```
Make the script executable:

```bash
chmod +x ~/vio_measure.sh
```

The command below runs the script three times. Allow about 10 minutes for the run to be complete.

```bash
for r in 1 2 3; do ~/vio_measure.sh ~/vio_runs/r$r; done
```

Each run should report an output of this form:

```output
== performance, 1500000 kHz
VIO CPU=188.7% RSS=85.0 MiB
VIO PSS=72.2 MiB
BPU=0.0%
frame time: mean=133.8 ms p50=143.6 ms p95=183.0 ms
...
```

A CPU reading of 100% means one full core. Resident set size (RSS) counts the process's memory in RAM, including shared pages. Proportional set size (PSS) divides the cost of those pages among the processes that use them. Frame times come from sampled `[TIME]` log entries.

## Results

The script reported the `performance` governor and 1.5 GHz at the end of each run.

| Run | VIO CPU | Memory (RSS) | Mean frame time |
| --- | --- | --- | --- |
| 1 | 185.7% | 87.7 MiB | 136.1 ms |
| 2 | 185.5% | 88.2 MiB | 133.3 ms |
| 3 | 185.8% | 87.2 MiB | 136.0 ms |

On the **RDK X5**, check the input bag to see how often a stereo pair arrives during playback.

```bash
source "$HOME/vims-replay/setup.bash"
ros2 bag info "$HOME/lp2-tumvi/room1_512_vertical"
```

Look for `Duration` and the message count for the stereo image topic, `/sub_image_combine_raw`.

```output
Files:             room1_512_vertical.db3
Bag size:          1.4 GiB
Storage id:        sqlite3
Duration:          141.050428000s
Start:             Mar  9 2018 01:31:48.181901469 (1520530308.181901469)
End:               Mar  9 2018 01:34:09.232329469 (1520530449.232329469)
Messages:          30943
Topic information: Topic: /sub_image_combine_raw | Type: sensor_msgs/msg/Image | Count: 2821 | Serialization Format: cdr
                   Topic: /drobotics_imu/bmi08x_imu | Type: sensor_msgs/msg/Imu | Count: 28122 | Serialization Format: cdr
```

Each message on `/sub_image_combine_raw` contains one stereo pair. Divide its count of 2,821 by the bag duration of about 141 seconds to get about 20 pairs per second, or one every 50 ms at normal playback speed.

The VIO log, however, shows that the node takes about 135 ms per processed frame. With a new stereo pair arriving every 50 ms, it is evident that the node falls behind and drops images from its queue.

## Find the bottleneck with perf

On the **RDK X5**, start the VIO node with the launch command under **Replay the bag in real time** on page 4. Then follow **Play the bag**, with the Foxglove bridge stopped.

Find `process started with pid [N]` for `drobotics_vio_node` in the launch terminal. In another **RDK X5** terminal, run the following command and enter the number inside the brackets.

```bash
read -r -p "VIO process ID: " VIO
```

After about 25 seconds of playback, record 30 seconds of user-space CPU cycles in that same terminal while playback is still running.

```bash
perf record -F 999 -g -e cycles:u -p "$VIO" -o ~/vio_perf.data -- sleep 30
```

Group the samples by library to see where the node spends its CPU time.

```bash
perf report -i ~/vio_perf.data --no-children --sort dso -g none --stdio | grep -E "^\s+[0-9]" | head -8
```

The example shows a 30-second profile from the Fast DDS setup on page 2.

```output
    23.47%  libopencv_imgproc.so.4.5.4d
    23.39%  libopencv_video.so.4.5.4d
    22.81%  libopencv_core.so.4.5.4d
     8.79%  libdrobotics_vio_lib.so
     7.83%  libopencv_calib3d.so.4.5.4d
     7.12%  libc.so.6
     1.78%  libfastrtps.so.2.6.10
     0.82%  libdrobotics_vio_lib_component.so
```

OpenCV accounts for about three quarters of the sampled cycles. The library report includes those cycles even where missing OpenCV symbols leave individual functions listed by address.

Group the samples by library and function to see which stages account for the most cycles. The first percentage includes cycles in called functions. The second counts cycles in the function itself. Missing frame pointers can cause `--children` to undercount the first percentage.

```bash
perf report -i ~/vio_perf.data --children --sort dso,sym -g none --stdio | \
  grep -E "ov_msckf::(VioManager|Updater|StateHelper|Propagator)|ov_core::TrackKLT" | head -8 | cut -c1-130
```

Look for the `TrackKLT` entries and the estimator update in the output.

```output
    53.33%     0.00%  libdrobotics_vio_lib.so                                    [.] ov_msckf::VioManager::track_image_and_update
    44.15%     0.00%  libdrobotics_vio_lib.so                                    [.] std::_Function_handler<void (cv::Range const&
    41.97%     0.01%  libdrobotics_vio_lib.so                                    [.] ov_core::TrackKLT::feed_new_camera
    19.53%     0.01%  libdrobotics_vio_lib.so                                    [.] ov_core::TrackKLT::feed_stereo
    16.36%     0.06%  libdrobotics_vio_lib.so                                    [.] ov_core::TrackKLT::perform_detection_stereo
     8.55%     0.11%  libdrobotics_vio_lib.so                                    [.] ov_msckf::VioManager::do_feature_propagate_up
     4.02%     0.04%  libdrobotics_vio_lib.so                                    [.] ov_msckf::UpdaterMSCKF::update
     2.61%     0.16%  libdrobotics_vio_lib.so                                    [.] ov_msckf::StateHelper::EKFUpdate
```

The `TrackKLT` front end finds and tracks features in the stereo images. Its `feed_new_camera` entry accounts for about 42% of the sampled cycles including calls. The estimator uses those features and the IMU readings to update the pose, and its `do_feature_propagate_update` entry accounts for about 9%. The reports point to feature tracking as the bottleneck in this replay.

Stop the VIO node and bag playback with **Ctrl+C** in their terminals.

## Restore the CPU governor

Restore the CPU governor you saved before the measurements.

```bash
cat ~/vio_governor.txt | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
```

## What you have accomplished

You measured CPU use, memory use, and frame time during real-time replay and used `perf` to identify stereo feature tracking as the main CPU cost. On the next page, you use these measurements as a baseline for testing a lower frame rate and fewer features.
