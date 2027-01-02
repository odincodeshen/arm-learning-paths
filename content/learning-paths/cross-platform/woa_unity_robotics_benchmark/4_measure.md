---
title: Measure simulation performance
description: Read an Arm64 trial report, check robot behavior, and calculate real-time factor and scheduled decisions per second.
weight: 5
draft: true
layout: learningpathall
---

## Time one 256-robot run

Close other heavy applications. Keep the PC on the same power plan and power source throughout the experiment. Record your Unity version, CPU, GPU, graphics driver, and power settings. Use PowerShell 7 in the project root.

```powershell
$sample = .\Scripts\Measure-Fleet.ps1 -Mode Offscreen -Counts 256 -Warmup 3 -Seconds 10 -Repeats 1 -PassThru
$sample.FullName
```

The script checks that the executable and `UnityPlayer.dll` both have Arm64 headers, then starts a fresh Player. **Offscreen** renders to a 1280 × 720 texture with Direct3D 12 and keeps real-time pacing. It omits the dashboard and display presentation. You won't see a window.

The script prints a unique `Results` folder. Keep its `summary.csv`, `r1-n256.json`, and `r1-n256.log` together. The CSV lets you compare trials. The JSON contains the unrounded values from one trial.

## Check the workload before the frame rate

```powershell
$run = Get-Content -LiteralPath (Join-Path $sample.DirectoryName 'r1-n256.json') -Raw | ConvertFrom-Json
$run | Select-Object architecture,backend,model,mode,robots,healthy,moving,changing,reached,contacts
```

Check for `Arm64`, `CPU`, `Crawler`, `Offscreen`, and 256 robots. The [runtime check](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/Assets/Benchmark/CrawlerPolicyInfo.cs) reads the architecture of the running process and the backend of the inference worker. This tells you which device ran the model, even when a GPU rendered the scene. If `healthy` is false, inspect the log and the following counters before using the timing.

| Counter | What the project requires |
| --- | --- |
| `changing` | Every robot's first action value changes at least twice. |
| `moving` | At least 95% travel one unit or more and stay upright for at least 70% of steps. |
| `reached` | At least 80% touch a target at least once. |
| `resets` and `timeouts` | Their sum is at most 10% of the robot count. |

In one reference run on an NVIDIA RTX Spark N1X, all 256 robots moved, changed actions, and reached a target. They made 813 contacts. Counting distinct robots prevents a few fast robots from hiding an inactive group.

## Separate simulated time from wall time

Real-time factor (RTF) divides simulated seconds by elapsed wall seconds. Frames per second (FPS) counts render loops per wall second in this mode. To estimate scheduled decisions, multiply the decision rounds by the robot count. Use `batches` from the report because the timing window can start between two decisions.

```powershell
[pscustomobject]@{
    RTF = [math]::Round($run.steps * $run.dt / $run.seconds, 4)
    FPS = [math]::Round($run.frames / $run.seconds, 1)
    Scheduled = [long]$run.batches * $run.robots
    FleetPerSecond = [math]::Round($run.batches * $run.robots / $run.seconds, 1)
    PerRobotPerSecond = [math]::Round($run.batches / $run.seconds, 2)
} | ConvertTo-Json
```

The reference Player used Unity 6000.6.11f1, the CPU backend, a three-second warm-up, and a ten-second measurement. It recorded 750 physics steps and 150 decision rounds in 10.0007 seconds.

```output
{
  "RTF": 0.9997,
  "FPS": 41.1,
  "Scheduled": 38400,
  "FleetPerSecond": 3839.7,
  "PerRobotPerSecond": 15.0
}
```

The estimated 3,839.7 scheduled decisions per second closely match the 3,840 you predicted. This assumes every robot participates in each scheduled round. The report doesn't count individual model invocations. The `decisionStepMs` timer includes observation collection and action delivery as well as inference.

## What you have learned

You can check an active workload and calculate simulation speed, rendering rate, and scheduled decision throughput from its report. A single run gives you a starting point. Repeat several fleet sizes to see which ones consistently keep up.
