---
title: Verify native execution and simulation results
description: Inspect a fresh verification report to check native ARM64 execution and the cargo transfer outcome.
weight: 5
draft: true
layout: learningpathall
---

## Collect a report from your own run

**Validation status:** Both PowerShell blocks below were executed verbatim with PowerShell 7.7.0 around a fresh, graphics-enabled ARM64 Player self-test on 2026-12-14. The fresh report and native execution checks passed. The manual Player-button sequence remains awaiting a recorded walkthrough.

The verifier writes a JSON report when a transfer completes. A file from an earlier run can remain on disk, so collect a new run with a known start time.

<!-- VERIFY: Record the manual Player-button procedure. The exact PowerShell blocks and report freshness were verified around an automatic self-test; early-close GUI behavior remains unverified. -->

On the WoA device, stop Editor Play Mode and close other copies of the Player so they cannot overwrite the same report. Keep the Player from your build open. In PowerShell, record the current UTC time before starting another transfer:

```powershell
$RunStartedUtc = [DateTimeOffset]::UtcNow
$RunStartedUtc.ToString('o')
```

Leave this PowerShell session open. In the Player, select **Run verification** and wait for the terminal result. Return to the same PowerShell session and read the report:

```powershell
$ReportPath = Join-Path $env:USERPROFILE 'AppData\LocalLow\DefaultCompany\UnitySmokeTest\verification-report.json'
Get-Content -LiteralPath $ReportPath -Raw
```

The report path comes from the current project identity and Unity's [Application.persistentDataPath](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/application/persistentdatapath). Your user profile path will differ. Read the JSON `utc` timestamp as printed and check that it is no earlier than the UTC start time from the first block. A stale or missing report does not establish success for this run.

## Check the architecture and physical result

Require all of the following for a successful native ARM64 transfer:

| Check | Required report value |
|---|---|
| Freshness | `utc` belongs to the transfer you just started |
| Process architecture | `processArchitecture` is `Arm64` |
| Native Windows host | `nativeHostArchitecture` reports native machine `0xAA64` and process machine `0x0000` |
| Transfer outcome | `result` is `PASS` |
| Release | `released` is `true` |
| Falling | `fell` is `true` |
| Floor collision | `groundContact` is `true` |
| Settling | `settled` is `true` |

The native-host query is implemented using Microsoft's [IsWow64Process2](https://learn.microsoft.com/en-us/windows/win32/api/wow64apiset/nf-wow64apiset-iswow64process2). Do not infer the Player architecture from the EXE filename or from `osArchitecture` alone.

For comparison, this is a **selected excerpt from the actual author report recorded on 2026-12-14**, not output from your run:

```json
{
  "utc": "2026-12-14T11:29:40.1210203Z",
  "processArchitecture": "Arm64",
  "nativeHostArchitecture": "Windows native machine: 0xAA64, process machine: 0x0000",
  "result": "PASS",
  "released": true,
  "fell": true,
  "groundContact": true,
  "settled": true
}
```

The [complete runtime report](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/docs/evidence/lp1-standalone-report.json) and [validation summary](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/docs/evidence/lp1-standalone-validation.json) record the reference configuration. The tested runtime source was `b4da872`; subsequent changes through the tutorial revision changed documentation only.

## Interpret what PASS proves

The success logic is defined in [SimulationVerifier.cs](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/Assets/SimulationVerifier.cs), with placement checks in `Workcell.cs`. It combines placement inside the destination tolerance with release, downward movement, a floor-collision callback, and a period of low speed.

Floor contact is latched after it is observed; it is not a continuous-contact guarantee. A 60-second timeout ends verification and can leave interactive movement running. If a run fails or is interrupted, retain its `reason` and timestamp rather than substituting a previous PASS report. Detailed thresholds and test limitations are in the [repository verification reference](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/docs/VALIDATION.md).

For a fresh report meeting the checks above, you have evidence that this Unity application ran natively on ARM64 Windows and completed its defined transfer checks on your device. This is a functional example with scripted carrying and a physical release. It does not establish robot-hardware accuracy, a performance advantage, or compatibility with every WoA device.

Press **Esc** to close the Player when you finish, and save a copy of the report if you want to retain your result before the next run overwrites it.

## What you have learned

You can obtain a report from your own run, distinguish native execution from a successful animation, and interpret the physical checks and their limits. You have a supplied Unity robotics example that you can open, run, build, and verify on Windows on Arm.
