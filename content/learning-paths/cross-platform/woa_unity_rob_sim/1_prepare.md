---
title: Prepare your environment and open the project
description: Check the Unity prerequisites and open a fixed revision of the supplied robot workcell on Windows on Arm.
weight: 2
draft: true
layout: learningpathall
---

## Run a robotics example on Windows on Arm

In this Learning Path, you will run a pick-and-place workcell using [Unity](https://unity.com/) on [Windows on Arm](https://learn.microsoft.com/en-us/windows/arm/overview). You will operate the supplied project in the Editor, build a native ARM64 Windows application, and inspect the result of a cargo transfer.

A game engine provides a scene, rendering, an update loop, and physics in one application. This example combines those facilities with a small robot controller. It gives you a concrete way to test a robotics simulation workflow on your WoA device.

The robot moves blue cargo into a green destination. You can preview the [continuous ARM64 demonstration recording](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/docs/images/robot-transfer-demo.gif).

**Draft â€” validation pending:** The project has an existing author ARM64 build and default self-test result. The complete reader procedure in this draft has not yet been replayed from start to finish.

## Check your prerequisites

Use Unity **6000.6.11f1 ARM64 Editor**, with **Windows ARM64 Mono Player support** installed and an appropriate Unity license activated. These are the versions and components used by the reference project. Review Unity's [system requirements, including Windows on Arm limitations](https://docs.unity.com/en-us/engine/6000.6/manual/get-started/install-and-upgrade/getting-started-installing-unity/system-requirements) before preparing your device.

This tutorial starts with Unity installed. Installing or upgrading the Editor is a separate preparation task. Use the version specified by `ProjectSettings/ProjectVersion.txt` when opening the downloaded project.

The recorded reference run used Windows 11 build 28020 on an NVIDIA RTX Spark N1X. That is one tested configuration; results on other WoA devices remain unverified. This tutorial makes no performance comparison.

## Get the supplied project

<!-- VERIFY: Download this exact archive through the browser, extract it on WoA, and confirm the project structure and import behavior. -->

**Procedure awaiting validation.** In your browser on the WoA device:

1. Download the [project source ZIP for revision 01cc626](https://github.com/odincodeshen/unity_woa_robot_workcell/archive/01cc626894ca7d1bc84cecd68ed203d11192ed9f.zip).
2. In File Explorer, extract the archive into a location you can write to.
3. Find the extracted directory containing `Assets`, `Packages`, and `ProjectSettings`. This directory is the Unity project root.

The tutorial fixes the source revision so that later repository updates do not change the exercise. You will use the existing scene and scripts; no scene construction or C# coding is required.

The repository's [MIT License and third-party notices](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/THIRD_PARTY_NOTICES.md) describe the source license scope. Install and license Unity separately.

## Open the project in Unity

<!-- VERIFY: Confirm the exact Unity Hub labels on the target installation, complete package restoration, and capture the opened scene. -->

**Procedure awaiting validation.** In Unity Hub:

1. Select **Projects > Add > Add project from disk**.
2. Select the project root you identified above.
3. Open it with Unity **6000.6.11f1** and wait for package restoration and compilation.
4. Select **File > Open Scene...** and open `Assets/Workcell.unity`. You can also open the scene asset by double-clicking its scene icon in the Project window; the C# script has the same name but a different icon.

Confirm that the title bar and Hierarchy show **Workcell**, rather than **Untitled**. Selecting the asset in the Project window alone does not open the scene.

The workcell objects are created when the scene runs. A stopped scene does not yet show the complete arm, floor, and cargo in the Hierarchy. The scene's `Workstation` object holds the script that creates them.

![Unity 6.6 Editor with the Workcell scene active, Play Mode stopped, and Camera, Light and Workstation in the Hierarchy. The Project window shows the supplied Workcell scene asset to open.#center](images/editor-scene.png "Open the supplied Workcell scene before entering Play Mode")

**Checkpoint awaiting validation:** The project opens without compilation errors and `Assets/Workcell.unity` is the active scene. Resolve import or compilation errors before continuing; a blank default scene is not this example.

## What you have learned

You have identified the required Unity version and the supplied scene that runs the workcell. The next task is to run the transfer and connect the visible actions to the controller and physics.
