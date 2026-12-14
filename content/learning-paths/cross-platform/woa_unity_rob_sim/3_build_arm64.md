---
title: Build and run a native ARM64 application
description: Use the project's build command to create a native ARM64 Windows Player and run it outside the Editor.
weight: 4
draft: true
layout: learningpathall
---

## Build the supplied scene

**Draft — validation pending:** A clean build from the exact tutorial source ZIP passed with the native ARM64 Editor on 2026-12-14, and its Player passed the default self-test. The exact GUI sequence below still needs a recorded walkthrough.

Unity calls the built application a **Player**. Its target architecture is a build setting, separate from the architecture of the Editor you used to open the project. Unity documents the available targets in its [Windows build settings reference](https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/windows/standalone-binaries).

<!-- VERIFY: Build from the menu in the specified native Editor, confirm installed ARM64 Mono support, and capture the menu and successful output. -->

In the Unity Editor on the WoA device:

1. Stop Play Mode.
2. Save any custom scene changes under a different scene name. The project's build command regenerates and overwrites `Assets/Workcell.unity`.
3. Select **Tools > Robot > Build ARM64**.
4. Wait for the build to complete. Check the Console for errors if it does not complete successfully.

![Unity Editor with Tools > Robot open and Build ARM64 visible below Build. Select Build ARM64 to use the project's native ARM64 build command.#center](images/build-arm64-menu.png "Build ARM64 menu in Unity 6.6; the reference capture uses the earlier RobotWorkcell project name")

The project's [BuildWorkcell.cs](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/Assets/Editor/BuildWorkcell.cs) explicitly selects `OSArchitecture.ARM64` for this command, generates the scene, and calls Unity's build pipeline. Use this named ARM64 command for the tutorial.

## Find and launch the Player

<!-- VERIFY: Confirm the output from the GUI build, launch it through File Explorer, and complete a manual default transfer outside the Editor. -->

In File Explorer, open the project root and locate:

```text
Build-ARM64/RobotWorkcell.exe
```

This is the output location defined by the build source. Keep the entire `Build-ARM64` directory together: the application also needs its data directory and runtime files. The source ZIP does not include a prebuilt Player.

Double-click `RobotWorkcell.exe`. Leave the default coordinates unchanged and select **Run verification** in the application window. Observe the transfer, then leave the Player open for the report check in the next section.

**Expected observation, awaiting GUI validation:** The standalone application displays the same workcell and completes a transfer. The window title may still say `UnitySmokeTest`, and the interface label is `Robot Transfer Workcell V4`; these names come from the supplied project.

![The ARM64 Player recording shows Success: cargo placed in green zone, with the blue cargo resting in the green destination to the left of the arm. The displayed green coordinates are X -2.00 and Z -1.50.#center](images/arm64-player.png "Recorded ARM64 Player result at the default left-side destination")

This reference frame comes from the same documentation recording as the GIF. It shows the Player's rendered result; it is not a capture of the GUI build procedure you just followed. The recording's verification passed, as documented in the repository's [recording provenance](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/docs/VALIDATION.md#evidence-archive).

A visible transfer shows that the application runs. The next task is to verify that this run is native ARM64 and that the result report belongs to a completed transfer.

## What you have learned

You have identified the build command and output directory for the native ARM64 Player. You are ready to connect the visible behavior to the runtime architecture and physical checks recorded by the verifier.
