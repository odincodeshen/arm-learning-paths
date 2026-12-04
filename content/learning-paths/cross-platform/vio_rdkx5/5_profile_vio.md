---
title: Measure and profile the VIO workload on Arm
description: Measure the CPU, memory, and output rate of the VIMS visual-inertial odometry node on the Arm Cortex-A55 cores of the RDK X5, and use perf to find where its CPU time goes.
weight: 6

layout: "learningpathall"
---

<!--
DRAFT (2026-10-30). Not reviewed. Numbers: evidence/run-20261026-01 (this page run as written: 3 runs, perf),
evidence/run-20261025-01 (performance/schedutil interleaved A-rep*, perf A-perf-rep*, offline E-offline-full*).
D-Robotics reply (D-ROBOTICS_LP2_REPLY_v1.md): results can be published with source, version and conditions;
keep the cycles:u and BPU notes; don't compare with "1.5 CPU @8fps"; don't infer the VIO input rate from 6 fps.
Open items before publishing:
- Offline bag mode CPU: 3 runs (30 s windows) 147.2 / 147.3 / 147.4% CPU, 81.3-82.5 MB RSS (run-20261030-01 F-offline-full3).
- OpenCV in the image has no symbols; decide whether to show the hex entries or only the DSO table.
- 2026-10-31: vio_measure.sh takes BAG and CFG from the environment (defaults unchanged) for page 6. Run as written
  with BAG/CFG set on 2026-10-31 (run-20261031-01 P6-verify); not re-run with the defaults after this change.
- Arm Performix System Utilization not re-run on the VIMS kernel (#2 May 12 2026); Code Hotspots unavailable
  (no CONFIG_FTRACE, checked in L1-8).
-->

## Overview

On the previous page, you ran the VIMS VIO node with a replayed dataset and saw that it can't process every frame at the camera rate. On this page, you measure what the node costs on the RDK X5 and where its CPU time goes:

1. Measure the CPU use, memory, and output rate of the VIO node, with the same conditions in every run.
2. Check that the node doesn't use the BPU.
3. Use `perf` to find the functions that use the most CPU time, and map them to the stages of the VIO pipeline.

The VIO node runs entirely on the Arm Cortex-A55 cores. This makes it a good example of a CPU-bound robotics workload. All numbers on this page were measured with the VIMS 0.0.6 test package from D-Robotics, the TUM-VI `room1` sequence, and the configuration from the earlier pages. They describe this workload under these conditions only.

## Fix the CPU frequency

CPU percentages depend on the CPU frequency. The default `schedutil` governor raises and lowers the frequency with the load, and the `performance` governor keeps it at the maximum. On the **RDK X5**, record the current governor so you can restore it later, and then fix the frequency at the maximum:

```bash
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor | tee ~/vio_governor.txt
echo performance | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
```

The RDK X5 has one frequency policy for all eight cores, so `policy0` sets all of them.

## Measure the VIO node

The script below runs one real-time replay and measures the VIO node. It starts the node and the bag player, waits 20 seconds for the node to initialize, and then samples the node for 100 seconds:

- CPU and RSS with `pidstat`, once per second
- Proportional set size (PSS) from `/proc/<pid>/smaps_rollup`, once per second
- The BPU load with `hrut_somstatus`, every few seconds
- The VIO output, with `ros2 bag record`

It also saves the processing time that the node logs for each frame.

On the **RDK X5**, save the script:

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
chmod +x ~/vio_measure.sh
```

With `-H`, `pidstat` prints the timestamp in one field. The script uses `%CPU` (field 8) and `RSS` in KiB (field 13). 100% CPU is one full core, so the RDK X5 has 800% in total. The frame time is the `total` value of the `[TIME]` lines that the node logs about twice per second, each for its latest frame, without the first 20 lines. It is a sample of the frames, not every frame.

Run three repetitions, and keep other work and the Foxglove bridge from page 4 off the RDK X5. Each run takes about 3 minutes:

```bash
for r in 1 2 3; do ~/vio_measure.sh ~/vio_runs/r$r; done
```

The example is from an earlier run with the full VIMS installation and Cyclone DDS.

```output
== performance, 1500000 kHz
VIO CPU=188.7% RSS=85.0 MiB
VIO PSS=72.2 MiB
BPU=0.0%
frame time: mean=133.8 ms p50=143.6 ms p95=183.0 ms
...
```

`hrut_somstatus` also tries to read some files that only `root` can read, so the script discards its error messages.

To get the pose output rate, count the recorded poses on your workstation, or run `ros2 bag info ~/vio_runs/r1/vio_out` on the RDK X5 after sourcing the setup from page 2 and divide the pose count by the duration.

## Results

The table shows three real-time runs with the full VIMS installation and Cyclone DDS. Each used a 100-second window after a 20-second warm-up, with the CPU fixed at 1.5 GHz:

| Run | VIO CPU | VIO RSS | VIO PSS | Frame time (mean / p50 / p95) | Pose output rate |
| --- | --- | --- | --- | --- | --- |
| 1 | 188.7% | 85.0 MiB | 72.2 MiB | 133.8 / 143.6 / 183.0 ms | 9.25 Hz |
| 2 | 188.4% | 85.3 MiB | 72.8 MiB | 135.1 / 144.6 / 180.5 ms | 9.26 Hz |
| 3 | 188.8% | 84.9 MiB | 72.3 MiB | 137.5 / 146.8 / 183.9 ms | 9.11 Hz |

On the smaller setup from page 2 with Fast DDS, a reference run at 1.5 GHz measured 186.3% CPU, 95.5 MiB RSS, and a mean frame time of 129.4 ms. It recorded 1,318 poses and logged 1,483 image queue drops.

The BPU load was 0% in every sample in the earlier runs. This shows only that the VIO node doesn't use the BPU. Other VIMS modules, such as StereoNet depth estimation, do run on the BPU. The bag player, which stands in for the camera, used about 9% CPU and 107 MB RSS. That is the cost of the input, not of the VIO node.

In an earlier set of runs that alternated the `performance` and default `schedutil` governors, both governors gave the same results: 189.7 to 190.3% CPU and 9.09 to 9.27 Hz. Under this load, `schedutil` also kept the cores at 1.5 GHz.

For comparison, in offline bag mode the node processed all 2,821 frames in about 254 seconds, about 11 frames per second. In three runs it used 147.2 to 147.4% CPU and 81 to 83 MB RSS.

## Profile the VIO node with perf

`perf` samples where the CPU spends its cycles. On the RDK X5, `perf_event_paranoid` is set to 2, so you can profile user-space code of your own processes, which is what the VIO node runs.

Start VIMS and bag playback as on the previous page, with Foxglove and its bridge stopped. After the node has run for about 25 seconds, record a 30-second profile of the VIO process on the **RDK X5**. Replace `<vio-pid>` with the PID printed by this VIO launch in `process started with pid [N]`.

```bash
VIO="<vio-pid>"
perf record -F 999 -g -e cycles:u -p "$VIO" -o ~/vio_perf.data -- sleep 30
```

Show which libraries the cycles were spent in:

```bash
perf report -i ~/vio_perf.data --no-children --sort dso -g none --stdio | grep -E "^\s+[0-9]" | head -8
```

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

Then show the VIO functions, including the time spent in the functions they call:

```bash
perf report -i ~/vio_perf.data --children --sort dso,sym -g none --stdio | \
  grep -E "ov_msckf::(VioManager|Updater|StateHelper|Propagator)|ov_core::TrackKLT" | head -8 | cut -c1-130
```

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

The first column includes the time in called functions, and the second column is the time in the function itself. The second line is the parallel stereo tracking work that `feed_stereo` runs with OpenCV.

Sort by both library and symbol, as here. With `--sort sym` alone, `perf report` can list the same function more than once, split across entries. The examples above are from one 30-second profile with Fast DDS on the setup from page 2.

## Interpret what you measured

The VIMS VIO node is based on OpenVINS, an open-source filter-based VIO. Its work for each frame has two parts:

- **The front end** finds features in the left and right images and tracks them from frame to frame with the Kanade-Lucas-Tomasi (KLT) method. This is the `TrackKLT` code, and most of its work happens in OpenCV image functions such as optical flow, corner refinement (`cornerSubPix`), and feature detection.
- **The back end** propagates the state with the IMU measurements and updates it with the tracked features in a multi-state constraint Kalman filter (MSCKF). This is the `do_feature_propagate_update` and `UpdaterMSCKF` code, mostly matrix operations with Eigen.

The profile shows that the front end dominates. About three quarters of the cycles are in OpenCV, and the filter update takes less than a tenth. The node uses about 1.9 cores, and with this load it needs about 130 milliseconds for a frame, while frames arrive every 50 milliseconds.

The measurements also tell you what doesn't change the result here:

- In the earlier tests with Cyclone DDS, the cores ran at their maximum frequency with both governors. With other workloads the governor can matter, so keep it fixed when you measure.
- The BPU doesn't take part in VIO, so it can't speed up this node without changes to the software.

To process every frame in real time, the node needs less work per frame or fewer frames, for example fewer features, a lower input frame rate, or smaller images. Those changes affect accuracy. Keep this measurement as the baseline: on the next page, you change one parameter at a time and record the processing speed, the dropped frames, and the trajectory error for each change.

## Limits of this profile

- The system OpenCV libraries don't include symbols, so `perf report` shows some OpenCV functions only as addresses. The library-level shares are still correct.
- `perf` here records user-space cycles (`cycles:u`) only. Time in the kernel, for example in the camera driver, and work on hardware accelerators such as the BPU aren't included.
- The call graphs use frame pointers, and some libraries don't keep them. The `--children` percentages are lower bounds.
- Arm Performix Code Hotspots isn't available on this RDK X5 image, because the kernel doesn't include the tracing file system that it needs. This is the same limit as on the RDK OS image without VIMS.
- All numbers are for the TUM-VI `room1` sequence at 512x512 pixels and 20 frames per second. With a different camera, resolution, or frame rate, the cost per frame and the share of the front end change. Don't compare them with resource figures in the VIMS documentation, which were measured under other conditions.

## Restore the CPU governor

When you finish, restore the governor that you recorded:

```bash
cat ~/vio_governor.txt | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
```

## What you have learned

You have:

- Measured the CPU use, memory, frame time, and output rate of the VIO node, with the same conditions in every run.
- Confirmed that the VIO node runs on the Arm CPU and doesn't use the BPU.
- Used `perf` to find that the image-processing front end, not the filter, uses most of the CPU time.
- Stated the conditions and limits that apply to these numbers.

On the next page, you change the input frame rate and the number of features, and find a setting in which the VIO node keeps up in real time on the Arm CPU.
