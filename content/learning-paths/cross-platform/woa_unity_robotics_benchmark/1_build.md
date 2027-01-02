---
title: Build and check a multi-robot simulation
description: Download the Unity project, inspect a recorded benchmark, and build a native Arm64 Player for your own measurements.
weight: 2
draft: true
layout: learningpathall
---

## Decide what counts as real time

How many robots can your [Windows on Arm](https://learn.microsoft.com/en-us/windows/arm/overview) PC simulate in real time? A fast frame rate can be misleading. Unity can draw several frames while the robots stay in the same physics state. To choose a fleet size, you'll check that the robots reach their targets, the simulation keeps up with your clock, and the scene renders smoothly.

[Watch the five-second recording](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/docs/crawler-fleet.gif) of one robot and the full fleet. Each robot follows its own green cube. When a robot touches its cube, the cube moves to a new location. Both views show the same run.

The [benchmark project](https://github.com/odincodeshen/unity_woa_robotics_benchmark) includes the [Unity ML-Agents Crawler](https://github.com/Unity-Technologies/ml-agents/tree/4649106d09088a6135397e0f8ed7015ec600834a/Project/Assets/ML-Agents/Examples/Crawler) and its pretrained policy. The Arm CPU runs inference and physics. The GPU renders the scene in the visual tests. You can start without Python or a training run.

## Get the project and check the recorded results

Open PowerShell 7 in a writable folder that doesn't already contain `unity_woa_robotics_benchmark`. Clone the project and select the revision used in this guide. The last command checks out a fixed snapshot. Keep this window open in the project root for all later commands.

```powershell
git clone https://github.com/odincodeshen/unity_woa_robotics_benchmark.git
Set-Location .\unity_woa_robotics_benchmark
git switch --detach 4af981f75213cb85eeebdc4457936da1183d9c6d
```

Before building anything, use the included [nine recorded trials](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/docs/evidence/Offscreen-3rounds.csv) to check the analysis script.

```powershell
.\Scripts\Get-FleetCapacity.ps1 -Csv .\docs\evidence\Offscreen-3rounds.csv | Format-Table -AutoSize
```

Look for these two lines above the table.

```output
Largest tested size passing all 3 round(s): 288 robots (Offscreen).
Next tested size: 320 robots (BELOW TARGET).
```

These numbers describe the reference PC. To measure your own machine, build the standalone Unity application, called the Player. The repository contains source files and the model. You create the executable locally.

## Build the Windows Arm64 Player

<!-- VERIFY: Confirm a clean build, the Hub menu sequence and the Console marker with an active Editor license. -->
1. In Unity Hub, [add the project from disk](https://docs.unity.com/en-us/hub/project-manage). Select the folder that contains `Assets`, `Packages`, `ProjectSettings`, and `Scripts`. Open it with Unity 6000.6.11f1 and wait for the packages to load.
2. Select **Tools > Robotics > Open Benchmark**. Check that the scene is `Assets/Benchmark/Benchmark.unity`. Unity creates the fleet from a template when the simulation starts.
3. With Play Mode off, select **Tools > Robotics > Build ARM64**. The [build script](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/Assets/Editor/BenchmarkTools.cs) selects Arm64 and copies the launch scripts into `Build-ARM64`.
4. Look for `BENCHMARK_ARM64_BUILD_COMPLETE` in the Console and `Build-ARM64\RoboticsBenchmark.exe` in the project folder. If either is missing, check the Console for build errors before continuing. Close the Editor so it doesn't compete with the Player.

## Verify the simulation

Return to the same PowerShell window. Keep the files next to the executable together.

```powershell
.\Scripts\Test-View.ps1
```

The check starts the Player in a hidden window, loads 256 robots, pauses the simulation, follows one robot, and reloads the scene with four robots. It checks the process architecture and the four robots' behavior. A successful run prints this line.

```output
PASS - 256-robot grid, pause, follow, switch to 4 robots and desktop trial
```

Open the printed folder under `Results`. Inspect `grid.png` and `follow.png`. They show the camera without the dashboard. If the check stops, read `view.log` in that folder. Use this test only to check functionality. Hidden windows can skip display work.

## What you have learned

You can distinguish the supplied reference results from a run on your own Arm64 Player. Next, follow one robot to see how the fleet shares a policy.
