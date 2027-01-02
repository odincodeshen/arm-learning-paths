---
title: Find the real-time simulation limit
description: Compare repeated rendered trials, identify the highest size that passes consistently, and interpret a separate headless stress test.
weight: 6
draft: true
layout: learningpathall
---

## Set a pass condition

For this experiment a rendered trial must pass the workload checks, achieve **RTF of at least 0.98**, and average **at least 30 FPS**. Require every round to pass before you choose a fleet size. Start with these project targets. Later, you'll raise the frame rate requirement to see how your choice changes.

## Repeat three nearby fleet sizes

In the same PowerShell session, keep the model, device, rendering mode, resolution, and trial lengths fixed. Change only the robot count. The script starts each trial in a new process. It reverses the order in round two and restores it in round three.

```powershell
$series = .\Scripts\Measure-Fleet.ps1 -Mode Offscreen -Counts 256,288,320 -Warmup 5 -Seconds 20 -Repeats 3 -PassThru
$series.FullName
```

Each of the nine trials warms up for five seconds and measures for 20 seconds. Allow extra time for process startup. Summarize the exact file returned by the script.

```powershell
$capacity = .\Scripts\Get-FleetCapacity.ps1 -Csv $series.FullName
$capacity | Select-Object Robots,Passes,MinRTF,MinFPS,WorstP95ms,MeanDecisionsPerSec,MeanPerRobot,Status | Format-Table -AutoSize
```

`PASS` means all three rounds passed. `MIXED` means some passed. `BELOW TARGET` means every round missed at least one timing target. Investigate `CHECK WORKLOAD` or `INCOMPLETE` before making a capacity claim. The script compares unrounded rates. Read the minimum RTF and minimum FPS separately because they can come from different runs.

## Interpret the nine trials

The reference runs used an existing Unity 6000.6.11f1 Arm64 Player, ML-Agents 4.2.0, and Inference Engine 2.6.1 on an NVIDIA RTX Spark N1X PC with 20 logical processors and the Balanced power plan. All nine trials used CPU inference and 1280 × 720 Direct3D 12 offscreen rendering. All nine passed the robot behavior checks. The plot shows each trial separately. A fleet passes only if all three points clear the required threshold in both panels and all three workloads are healthy.

![All three 256-robot and 288-robot trials meet the targets of 0.98 real-time factor and 30 FPS. All three 320-robot trials fall below both targets.#center](images/fleet-capacity.svg "Each dot represents one 20-second offscreen measurement on the reference PC.")

The last two columns show the mean scheduled decision rates across the three trials. The CSV retains more precision than the default PowerShell table.

| Robots | Passes | Minimum RTF | Minimum FPS | Worst p95 (ms) | Fleet decisions/s | Per robot/s |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 256 | 3/3 | 0.9982 | 41.04 | 37.10 | 3,839.9 | 15.00 |
| 288 | 3/3 | 0.9911 | 33.03 | 42.55 | 4,292.1 | 14.90 |
| 320 | 0/3 | 0.9452 | 27.78 | 50.26 | 4,562.6 | 14.26 |

**The largest fleet that passed all three rounds had 288 robots.** At 320 robots, the fleet scheduled more decisions per second in total, but it needed about 4,800 to keep pace. Each robot averaged only 14.26. The simulation fell behind even though all the robots kept moving.

The 95th percentile (p95) is the frame interval at or below which 95% of intervals fall. Compare the worst trial's p95 with 33.3 ms, the time budget for 30 FPS. A passing average can still hide occasional long frames.

To refine the estimate, repeat the same experiment with an intermediate count between the largest consistent pass and the next failure. If all sizes pass, try larger sizes. If none pass, try smaller ones. Repeat any unexpected reversal. Report the tested counts and conditions with your result. This experiment changes the entire simulation workload and has no serial inference baseline, so it cannot quantify a batching speedup.

## Try a 40 FPS target

Would you still choose 288 robots for a demo that needs at least 40 FPS? Use the same [recorded trials](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/docs/evidence/Offscreen-3rounds.csv) in PowerShell. Change only the frame rate requirement and check the unrounded results. This exercise works without a Player.

```powershell
$trials = Import-Csv .\docs\evidence\Offscreen-3rounds.csv
$trials | Group-Object robots | ForEach-Object {
    $passed = @($_.Group | Where-Object {
        $_.healthy -eq 'True' -and [double]$_.rtf -ge 0.98 -and [double]$_.fps -ge 40
    })
    "$($_.Name) robots passed $($passed.Count) of $($_.Count) rounds"
}
```

```output
256 robots passed 3 of 3 rounds
288 robots passed 0 of 3 rounds
320 robots passed 0 of 3 rounds
```

The largest consistent pass drops to **256 robots**. This is why it helps to pick a target before you choose a fleet size. The hardware and model stayed the same.

## Stress 1,024 robots without rendering

Run the next test from the project root with the desktop demo closed. This trial checks whether all 1,024 robots still move when you remove rendering and let physics run as fast as it can.

```powershell
$stress = .\Scripts\Measure-Fleet.ps1 -Mode Headless -Counts 1024 -Warmup 3 -Seconds 12 -Repeats 1 -PassThru
$stress.FullName
```

Read the headless report in the same PowerShell session.

```powershell
Import-Csv -LiteralPath $stress.FullName | Select-Object robots,mode,healthy,moving,reached,seconds,simulatedSeconds,rtf,fps,verdict
```

**Headless** disables rendering and removes real-time pacing. An FPS value of zero means the test didn't measure frames. Check simulated time, wall time, and robot behavior instead. Keep this result separate from the rendered sweep.

In one run on the same PC, all 1,024 robots moved and 983 reached a target. After a three-second warm-up, the Player advanced 5.33 simulated seconds in 12.06 wall seconds. The workload passed with `healthy` set to `True`, while RTF was 0.442 and the verdict was `BELOW REAL TIME`. Use this mode when you want to study progress without drawing frames.

## What you have learned

You can report a tested fleet size, the next larger result, and a separate headless stress result. For a desktop demonstration, verify the selected size again in the foreground because a visible window adds presentation and dashboard work.
