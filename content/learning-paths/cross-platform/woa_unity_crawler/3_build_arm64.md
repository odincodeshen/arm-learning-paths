---
title: Build and run a native ARM64 Crawler Player
description: Build the supplied Crawler scene for ARM64 Windows and identify the process architecture and inference backend in the standalone application.
weight: 4
draft: true
layout: learningpathall
---

## Build the scene for Windows on Arm

Unity calls a standalone application a **Player**. Play Mode runs inside the Editor. To check how the simulation runs outside the Editor, build a Player and check that process separately.

The Editor and Player have separate architecture settings. The supplied [CrawlerTools.cs](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/Assets/Editor/CrawlerTools.cs) selects `OSArchitecture.ARM64` and builds `CrawlerTutorial.unity` when you choose the project's ARM64 command. See the [Unity Windows build settings](https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/windows/standalone-binaries) for the available architecture options.

<!-- VERIFY: Confirm the exact GUI command and output on the pinned source ZIP. Capture Tools > Crawler with Play Mode stopped. -->
**Menu walkthrough pending.** An earlier automated build called the same build method. Check these steps in your Editor.

1. Stop Play Mode.
2. Select **Tools > Crawler > Build ARM64**.
3. Wait for the build to finish. In File Explorer, open the project root and find `Build-Crawler-ARM64`.
4. Check that the directory contains `CrawlerTutorial.exe`, `UnityPlayer.dll`, and the `CrawlerTutorial_Data` directory. Keep the entire build directory together.

The source ZIP contains the Unity project. The build creates the executable on your device.

## Check the running Player

<!-- VERIFY: Launch the Player from File Explorer. Capture the policy panel with the architecture, worker backend and controls, then confirm Esc closes this Player. -->
**Interactive check pending.** Double-click `CrawlerTutorial.exe`. In the **Pretrained policy** panel, look for three separate pieces of information.

| Display | What to check |
|---|---|
| Model | `Crawler` or `Crawler.onnx` identifies the supplied policy. |
| Architecture | `Arm64` identifies the running Player process. |
| Inference backend | `CPU` identifies the worker evaluating the model. |

The project reads the worker in [CrawlerPolicyInfo.cs](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/Assets/CrawlerDemo/CrawlerPolicyInfo.cs). If it reports `Unknown`, the sample couldn't identify the worker. You still need evidence for CPU inference. The graphics device used to draw the scene answers a separate question.

![The ARM64 Player renders a Crawler beside the green cube. A leg reaches the cube while the center of the body remains offset from the goal.#center](images/arm64-player.png "Scene capture from the automated walking check, with the interface excluded")

A visible robot lets you inspect movement. The next step checks the executable, the active policy, and the motion together. Press **Esc** to close the interactive Player before starting that check.

## What you have learned

You can locate the standalone build and distinguish its process architecture from the worker that evaluates the policy. Next, use the verifier to record both in a report from your own run.
