---
title: Build the Arm64 simulator and trace one decision
description: Build the Unity Player and follow the path from an observation through a joint command to a reward.
weight: 3
draft: true
layout: learningpathall
---

## Build the Windows Arm64 Player

The Unity Player is the executable that runs the physics simulation. Python starts it in training mode and communicates with it on your PC.

<!-- VERIFY: Walk through the Unity Hub and Editor menus interactively. The clean batch build used the same CrawlerTools.Build method. -->

1. In [Unity Hub](https://unity.com/download), check **Installs** for Unity 6000.6.11f1 Arm64 and Windows Arm64 Mono Player support. Confirm your Unity license is active.
2. Select **Projects > Add > Add project from disk**. Choose the folder that contains `Assets` and `train.py`.
3. Open the project and wait for Unity to import the packages. Select **Tools > Crawler > Open Crawler** to load `Assets/CrawlerDemo/CrawlerTutorial.unity`.
4. With Play Mode off, select **Tools > Crawler > Build ARM64**. Wait for the build to finish.

Look for `CRAWLER_ARM64_BUILD_COMPLETE` in the Unity Console. In the same PowerShell window, save the path for later and check that the file exists.

```powershell
$player = ".\Build-Crawler-ARM64\CrawlerTutorial.exe"
Test-Path -LiteralPath $player -PathType Leaf
```

The command returns the following result after a successful build.

```output
True
```

If you get `False`, check the Unity Console for build errors before continuing. Leave the Player closed. Launching it directly opens the pretrained demonstration. The Python trainer supplies the startup argument that switches the same application to training mode.

## Follow one decision

Open `Assets/CrawlerDemo/PpoBridge.cs`. Each `Arena` represents one simulated robot. Ten arenas share one policy. Follow one robot through a single decision.

| Stage | Code to inspect | What changes |
| --- | --- | --- |
| Observe | `Arena.Send` | Unity sends 32 values. These describe body motion and orientation, foot positions and ground contact, the goal offset and the movement cycle. |
| Act | `Policy.distribution` in `train.py` | PyTorch produces a distribution over 20 controls. During training it samples actions to explore different movements. |
| Simulate | `Arena.Apply` and `Physics.Simulate` | Unity applies 12 joint rotation commands and eight strength commands, then advances physics five times. |
| Score | `Arena.Score` | Unity measures how much closer the body moved and adds a small reward for staying upright. |

## Predict the reward

Suppose the horizontal distance falls from 12 to 11.8 units. The robot earns 0.2 for progress. If it stays fully upright, it earns another 0.015 for a total of 0.215. What happens if the next action takes it back to 12 units?

The distance term becomes −0.2. Even with the full upright bonus, the reward is −0.185. The policy gets feedback about each movement long before it can reach the cube.

The cube marks a position. An episode ends after 64 decisions, even if the robot passes the goal earlier. That makes the final distance a useful measure of whether it stayed near the goal.

## What you have learned

You traced one action through the simulator and calculated its reward. The trainer can now use many such decisions to update the policy.
