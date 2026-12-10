---
title: Tune VIO for real-time replay on the RDK X5
description: Change the stereo input rate and feature count one at a time, then compare VIO frame time, CPU use, dropped frames, and trajectory error on the RDK X5.
weight: 7

layout: "learningpathall"
---

## Overview

At 20 fps, the VIO node takes about 135 ms to process a frame, with a new stereo pair arriving every 50 ms. The `perf` results show that detecting and tracking features takes most of the CPU time.

Use one of your previous runs at **20 fps and 200 features per camera** as the baseline. You will test two changes to see whether VIO can process every frame in real time:

- Lower the replay rate from 20 fps to 6.7 fps.
- Keep the replay rate at 6.7 fps and reduce the tracked feature limit to 100 per camera.

## Download the 6.7 fps bag

On the **RDK X5**, download a prepared ROS bag offering a rate of 6.7 fps, and verify its checksum.

```bash
cd ~/lp2-tumvi
release_url="https://github.com/arm-education/visual-inertial-odometry-on-rdk-x5/releases/download/v1.0.0"
archive=rdkx5-vio-room1-6.7fps-v1.0.0.tar.gz
curl -fLO "$release_url/$archive"
curl -fLO "$release_url/$archive.sha256"
sha256sum -c "$archive.sha256" && tar -xzf "$archive"
```

Check the stereo image and IMU message counts in the extracted bag.

```bash
source "$HOME/vims-replay/setup.bash"
ros2 bag info "$HOME/lp2-tumvi/room1_512_vertical_s3"
```

```output
Duration:          141.050428000s
...
Messages:          29063
Topic information: Topic: /sub_image_combine_raw | Type: sensor_msgs/msg/Image | Count: 941 | Serialization Format: cdr
                   Topic: /drobotics_imu/bmi08x_imu | Type: sensor_msgs/msg/Imu | Count: 28122 | Serialization Format: cdr
```

The `room1_512_vertical_s3` bag contains 941 stereo pairs and 28,122 IMU samples.

## Measure the effect of a lower frame rate

Select the `performance` governor again to match the setup for the baseline recordings.

```bash
echo performance | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
```

Rerun the measurement script once. Allow about three minutes for the run to complete.

```bash
BAG="$HOME/lp2-tumvi/room1_512_vertical_s3" \
  CFG="$HOME/lp2-tumvi/config/tumvi_512/estimator_config.yaml" \
  ~/vio_measure.sh ~/vio_runs/rt_s3_np200
```

## Measure the effect of tracking fewer features

On the **RDK X5**, copy the configuration and set `num_pts` to 100. Copy the whole folder so the new configuration can still find the camera and IMU calibration files.

```bash
cd ~/lp2-tumvi/config
mkdir -p np100
cp -r tumvi_512/. np100/
sed -i 's/^num_pts: 200 /num_pts: 100 /' np100/estimator_config.yaml
grep -H '^num_pts:' tumvi_512/estimator_config.yaml np100/estimator_config.yaml
```

Check that the original still shows 200 and the copy shows 100. Run the measurement again using the same 6.7 fps bag.

```bash
BAG="$HOME/lp2-tumvi/room1_512_vertical_s3" \
  CFG="$HOME/lp2-tumvi/config/np100/estimator_config.yaml" \
  ~/vio_measure.sh ~/vio_runs/rt_s3_np100
```

## Check dropped frames and trajectory error

Record CPU use and mean frame time from the script output. Count `drop image` lines in each run's `vio.log` to see whether the node kept up. The commands here use `r1` from page 5 as the baseline.

```bash
for run in r1 rt_s3_np200 rt_s3_np100; do
  printf "%s: " "$run"
  grep -c "drop image" "$HOME/vio_runs/$run/vio.log"
done
```

On the **RDK X5**, restore the governor you saved on page 5.

```bash
cat ~/vio_governor.txt | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
```

On your **workstation**, copy the three pose bags to new folders. Replace `<x5-user>` and `<x5-address>` with your RDK X5 username and IP address. If you use different destination names, use those names in the evaluation command.

```bash
scp -r "<x5-user>@<x5-address>:vio_runs/r1/vio_out" "$HOME/tumvi/rt20_np200"
scp -r "<x5-user>@<x5-address>:vio_runs/rt_s3_np200/vio_out" "$HOME/tumvi/rt_s3_np200"
scp -r "<x5-user>@<x5-address>:vio_runs/rt_s3_np100/vio_out" "$HOME/tumvi/rt_s3_np100"
```

Compare each bag with the motion-capture ground truth using the evaluator from page 4. Record the position RMSE for each run.

{{< tabpane code=true >}}
  {{< tab header="Linux or macOS" language="bash">}}
for run in rt20_np200 rt_s3_np200 rt_s3_np100; do
  printf "%s\n" "$run"
  "$HOME/tumvi/venv/bin/python" "$HOME/tumvi/eval_vio_vs_mocap.py" \
    "$HOME/tumvi/$run" "$HOME/tumvi/dataset-room1_512_16/mav0"
done
  {{< /tab >}}
  {{< tab header="Windows PowerShell" language="powershell">}}
$workDir = "$HOME\tumvi"
foreach ($run in "rt20_np200", "rt_s3_np200", "rt_s3_np100") {
  Write-Output $run
  & "$workDir\venv\Scripts\python.exe" "$workDir\eval_vio_vs_mocap.py" `
    "$workDir\$run" "$workDir\dataset-room1_512_16\mav0"
}
  {{< /tab >}}
{{< /tabpane >}}

## Compare the results

Compare your runs in order. The first comparison shows the effect of giving VIO more time between stereo pairs. The second shows the effect of reducing the work VIO does per pair.

| Input rate | Features per camera | VIO CPU | Dropped stereo pairs | Position RMSE |
| --- | --- | --- | --- | --- |
| 20 fps | 200 | 190% | About 1,530 of 2,821 | 0.35 to 0.57 m |
| 6.7 fps | 200 | 178% | 3 of 941 | 0.732 m |
| 6.7 fps | 100 | 94% | 0 of 941 | 0.304 m |

Lowering the input rate cut the number of dropped pairs while VIO still used about 1.8 cores. At the same 6.7 fps, tracking 100 features cut the mean frame time from 143 ms to 77 ms.

## Summary

You ran a stereo VIO workload on the RDK X5 and measured its performance on the Arm CPU. At 20 fps, frames arrived faster than the node could process, causing some frames to be dropped. Profiling showed that stereo feature tracking was the largest CPU cost.

At 6.7 fps, with the node configured for 100 features per camera, the reference run logged 0 dropped frames and averaged less than one full core’s worth of CPU use.

