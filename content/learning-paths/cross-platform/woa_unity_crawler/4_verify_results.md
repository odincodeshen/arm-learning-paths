---
title: Verify ARM64 execution, CPU inference, and walking
description: Run the supplied PowerShell verifier and use a fresh JSON report to distinguish stable walking from reaching a target.
weight: 5
draft: true
layout: learningpathall
---

## Collect evidence for one run

The five-target course asks whether the Crawler can reach each cube. The walking check asks whether a native ARM64 Player can use CPU inference to keep the Crawler moving and upright. It starts a **separate, single-target episode** and measures up to 20 simulated seconds. It can finish early on contact or failure.

<!-- VERIFY: Execute this exact command in PowerShell at the root of a freshly extracted a5ca2c9 project after the manual ARM64 build. Keep the Evidence path and the console result. -->
**Command replay pending.** The author used this check with a custom results directory. To run it with the default output location, open [PowerShell](https://learn.microsoft.com/en-us/powershell/) in the project root on the Windows on Arm device, where you can see both `Scripts` and `Build-Crawler-ARM64`.

```powershell
.\Scripts\Verify-Crawler.ps1 -Mode walking -Capture
```

**Expected result pending replay.** Look for the line beginning with `Evidence` and wait for the command to finish. The [verification script](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/Scripts/Verify-Crawler.ps1) starts a background Player, so you can follow the run in PowerShell. It checks the ARM64 executable header before launch and checks the exit code, run identifier, report time, and completion marker afterward.

Open the exact directory printed by the script. By default it creates a new subdirectory under `TestResults\Crawler` for each invocation. Open `crawler-report.json` in a text editor. Keep `player.log` and `trace.csv` for diagnosis. The optional `-Capture` switch also saves a scene image as `scene.png`.

## Check the report

Use the report from the directory just printed. Its `runId` should match the directory name. The following fields come from **one author run on December 14, 2026**. Your identifier and outcome can differ.

```json
{
  "runId": "5a37d67dd0064967b16f56f2d449ec16",
  "unity": "6000.6.11f1",
  "processArchitecture": "Arm64",
  "actualBackend": "CPU",
  "result": "PASS",
  "inferenceObserved": true,
  "agents": 1,
  "walkingAgents": 1,
  "unexpectedResets": 0,
  "failuresDuringCheck": 0,
  "episodeOutcome": "SUCCESS"
}
```

Read the report in this order.

| Question | Evidence to look for |
|---|---|
| Did the Player run natively? | `processArchitecture` is `Arm64`. The file name alone cannot tell you this. |
| Did the policy produce actions on the CPU? | `actualBackend` is `CPU`, `inferenceObserved` is `true`, and `metrics[0].actionChanges` records changing commands. |
| Did the Crawler walk? | `result` is `PASS`, `agents` and `walkingAgents` are both 1, and `unexpectedResets` and `failuresDuringCheck` are both 0. |
| Did it reach this goal? | `episodeOutcome` is `SUCCESS` when the robot touches the cube. A full measurement can end with `MEASURED` and still pass the walking check. |

## Understand what counts as walking

A robot can move its legs while remaining in one spot. The [walking verifier](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/Assets/CrawlerDemo/CrawlerVerification.cs) requires both a horizontal path and a maximum displacement of at least three Unity units. It also requires an upright posture in at least 70% of samples, foot contact in at least 20%, at least 20 changes in the action values, and no episode reset during measurement.

The example above passed and touched its goal. If your result differs, read `reason` and `episodeReason` in that run's report. If the script stopped before producing a report, retain the PowerShell error and any log it created. A previous report cannot establish the result of the current run.

See the [validation guide](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/docs/VALIDATION.md) for the separate five-target test and other reference runs.

## What you have learned

You can use a fresh report to check native ARM64 execution, CPU inference, and physical walking on your Windows on Arm device. Reaching a target is a separate outcome. These checks establish what this sample did in one run and make no comparison of device performance.
