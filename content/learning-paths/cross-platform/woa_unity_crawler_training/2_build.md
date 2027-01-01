---
title: Build the Arm64 simulator and trace one decision
description: Build the Unity Player and follow the path from an observation through a joint command to a reward.
weight: 3
draft: true
layout: learningpathall
---

## Build the Windows Arm64 Player

The Unity Player is the executable that runs the physics simulation. Python starts it in training mode and communicates with it on your PC.

1. In Unity Hub, check **Installs** for Unity 6000.6.11f1 Arm64 and Windows Arm64 Mono Player support. Confirm your Unity license is active.
2. To [add the project from disk](https://docs.unity.com/en-us/hub/project-manage), select **Projects > Add > Add project from disk**. Choose the folder that contains `Assets` and `train.py`.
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

Open `Assets/CrawlerDemo/PpoBridge.cs` in your code editor. Each `Arena` represents one simulated robot. Ten arenas share one policy. You can follow one decision without changing the code or rebuilding the Player.

Search for `a.Apply(reader)`. These three lines show how Unity handles a set of actions from Python.

```csharp
foreach (var a in arenas) a.Apply(reader);
for (int k=0;k<Repeat;k++) Physics.Simulate(Time.fixedDeltaTime);
foreach (var a in arenas) a.Score();
```

Unity applies the actions to all ten robots, advances the shared simulation five times (`Repeat = 5`) and scores each robot. Use the table to trace where the actions come from and how the results return to Python.

| Stage | Code to inspect | What changes |
| --- | --- | --- |
| Observe | `Arena.Send` | Unity sends 32 values. These describe body motion and orientation, foot positions and ground contact, the goal offset and the movement cycle. |
| Act | `Policy.distribution` in `train.py` | PyTorch produces a distribution over 20 controls. During training it samples actions to explore different movements. |
| Simulate | `Arena.Apply` and `Physics.Simulate` | Unity applies 12 joint rotation commands and eight strength commands, then advances physics five times. |
| Score | `Arena.Score` | Unity measures how much closer the body moved and adds a small reward for staying upright. |

## Predict the reward

In `PpoBridge.cs`, search for `public void Score()` to see how Unity calculates the reward for one robot.

```csharp
public void Score()
{
    float next = Distance-Remaining();
    upright = Mathf.Clamp01(agent.body.up.y);
    reward = next-progress + 0.015f*upright;
    progress = next;
}
```

`next` measures total progress since the robot started. Subtracting the previous value, `progress`, gives the distance gained in this decision. The upright bonus ranges from 0 to 0.015. The last line saves the new progress for the next decision.

Keep `0.015f` for your first training run. In the optional experiment, you can change this weight and test whether a larger bonus keeps the robot more upright.

Suppose the horizontal distance falls from 12 to 11.8 units. The robot earns 0.2 for progress. If it stays fully upright, it earns another 0.015 for a total of 0.215. What happens if the next action takes it back to 12 units?

The distance term becomes −0.2. Even with the full upright bonus, the reward is −0.185. The policy gets feedback about each movement long before it can reach the cube.

The cube marks a position. An episode ends after 64 decisions, even if the robot passes the goal earlier. That makes the final distance a useful measure of whether it stayed near the goal.

## What you have learned

You built a native Windows Arm64 Unity Player that simulates ten robots sharing one policy. You traced how the Python trainer on the same PC receives an observation, sends joint commands to Unity and gets a reward for the resulting movement.
