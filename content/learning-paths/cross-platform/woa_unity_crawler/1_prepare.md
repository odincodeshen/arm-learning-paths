---
title: Open the Crawler project on Windows on Arm
description: Check the Unity prerequisites, download a fixed revision of the Crawler sample, and open the supplied tutorial scene.
weight: 2
draft: true
layout: learningpathall
---

## See the task before you start

Watch what happens when the robot touches the first green cube. The target moves to the right, and the robot has to turn while staying upright. How does it choose which legs to move?

![The Crawler touches a green cube, turns toward its next location, and reaches all five targets. The overhead view tracks the blue path through each change of direction.#center](images/crawler-demo.gif "One continuous ARM64 run with 15 units between targets, shown at 1.6× speed")

In this Learning Path, you'll run a four-legged robot in [Unity](https://unity.com/) on [Windows on Arm](https://learn.microsoft.com/en-us/windows/arm/overview). Unity simulates the joints, gravity, and contact with the floor. A **policy** maps the robot's observations to commands for its joints.

The project includes a policy trained with reinforcement learning from the [Unity ML-Agents Toolkit](https://github.com/Unity-Technologies/ml-agents). You'll use the existing weights to make decisions on the CPU. This is called **inference**. You can start here without another Learning Path, a training environment, or a physical robot.

The recording combines two cameras and a progress counter for this demonstration. In the application, you switch between the two views. Later, you'll build a standalone application and use a fresh report to check which processor architecture and inference backend it used.

## Check your Unity installation

Use the **Unity 6000.6.11f1 ARM64 Editor** with **Windows ARM64 Mono Player support** and an activated license. The [project version file](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/ProjectSettings/ProjectVersion.txt) identifies the Editor version. Review the [Unity 6.6 system requirements](https://docs.unity.com/en-us/engine/6000.6/manual/get-started/install-and-upgrade/getting-started-installing-unity/system-requirements) for your device before you start.

## Download the project and open the scene

<!-- VERIFY: Replay the browser ZIP download, File Explorer extraction, Hub import and scene selection on a clean Windows on Arm installation. -->
**Draft check pending.** The project revision is pinned. The steps below still need a complete walkthrough from the ZIP.

1. Download the [Crawler source ZIP at revision a5ca2c9](https://github.com/odincodeshen/unity_woa_crawler_inference/archive/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893.zip) on your Windows on Arm device.
2. Extract it to a writable folder. Find the directory that contains `Assets`, `Packages`, and `ProjectSettings`. This is the project root you'll use throughout the tutorial.
3. In [Unity Hub](https://unity.com/download), select **Projects > Add > Add project from disk** and choose the project root.
4. Open the project with **6000.6.11f1**. Wait for Unity to restore the packages and compile the scripts.
5. In the Editor, select **Tools > Crawler > Open Crawler**. The project menu opens `Assets/CrawlerDemo/CrawlerTutorial.unity`.

**Checkpoint pending verification.** Look for **CrawlerTutorial** in the Hierarchy. If you see **Untitled**, open the scene file from the Project window before pressing **Play**. The project also contains the upstream example scene. The tutorial controls belong to **CrawlerTutorial**.

The [third-party notices](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/THIRD_PARTY_NOTICES.md) identify the model and example assets. Unity software is licensed separately.

## What you have learned

You've identified the supplied scene and the role of the pretrained policy. Next, follow the robot through a turn and connect its motion to the decisions the policy makes.
