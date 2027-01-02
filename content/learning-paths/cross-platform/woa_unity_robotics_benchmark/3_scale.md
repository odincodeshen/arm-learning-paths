---
title: Scale from one robot to 256
description: Change the number of independent arenas and predict how many decisions per second the fleet needs.
weight: 4
draft: true
layout: learningpathall
---

## Establish a baseline

<!-- VERIFY: Manually check the foreground preset sequence and keyboard shortcuts on the review build. -->
Press **V** to return to the grid. On the **Crawler fleet** panel, select **1**. Watch the robot touch the green cube. The **Goals** counter increases each time a robot touches its target. The same robot can score more than once.

Press **P** to pause. Locate the robot and the cube. Press **P** again to resume. Select **16**, then **64**, then **256**. Each change reloads the scene, so start a fresh observation at each size. Within each grid, robots pursue independent targets in one Unity physics scene.

![A 16 by 16 grid contains 256 arenas, each with one small blue robot and a green target at a different position.#center](images/grid-256.png "At 256 robots, use the grid to check that movement continues across the whole scene.")

The camera images omit the dashboard. In the running Player, use the body and joint counts to confirm the selected size. Each robot contributes nine dynamic bodies and eight joints. The dashboard excludes the target from the body count.

## Calculate the required decision rate

In this project Unity advances physics about 75 times per simulated second. Each robot requests one decision every five steps. At real-time speed, the fleet therefore needs about 15 decisions per robot per wall-clock second.

| Robots | Robot bodies | Joints | Required decisions/s at 1× |
| ---: | ---: | ---: | ---: |
| 1 | 9 | 8 | 15 |
| 16 | 144 | 128 | 240 |
| 64 | 576 | 512 | 960 |
| 256 | 2,304 | 2,048 | 3,840 |

At 256 robots, check for **2,304 bodies** and **2,048 joints**. Look at **Real-time factor** and **Frame rate**. If the Player renders 40 frames per second, does each robot make 40 decisions per second? Each robot still requests about 15 decisions per simulated second. Unity can run multiple physics steps between frames or draw several frames between steps.

How many decisions would 320 robots need? Multiply 320 by 15 to get about **4,800 decisions per second**. Keep this number for the final comparison. Press **Esc** to close the demo so it won't compete with the benchmark.

## What you have learned

You can verify the fleet size and estimate its decision demand. Next, use a timed run to compare that estimate with the rate the Player actually schedules.
