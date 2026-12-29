---
title: Prepare the Crawler project and Arm64 Python
description: Get the Unity training sample and prepare a CPU build of PyTorch on Windows on Arm.
weight: 2
draft: true
layout: learningpathall
---

## Give the robot a goal

A four-legged robot starts 12 Unity units from a green cube. It has 64 decisions to get closer. You give it a reward for making progress and let it learn how to move its legs. At the end, you can run the same test with the weights it started with and the weights it learned.

On one [Windows on Arm](https://learn.microsoft.com/en-us/windows/arm/overview) PC, [Unity](https://unity.com/) simulates the robot and [PyTorch](https://pytorch.org/) trains a **policy** on the CPU. A policy turns observations about the robot and its surroundings into joint commands. You can choose a small or large network. You only need to train one to complete this exercise.

The sample uses the robot, joint controls and scene assets from [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents). It adds a C# training interface and a Python trainer. You can start here without completing another Learning Path or installing the ML-Agents Python trainer.

## Open the training project

[Download the Crawler training project (ZIP)](https://github.com/odincodeshen/unity_woa_crawler_training/archive/45c288752dcb0f87c1674c79fa3d3e66d398dcf0.zip) and extract it to a short, writable path on your PC. The archive contains the [tested GitHub revision](https://github.com/odincodeshen/unity_woa_crawler_training/tree/45c288752dcb0f87c1674c79fa3d3e66d398dcf0). Open the extracted project folder and check that both `models\small` and `models\large` are present.

In File Explorer, locate the folder that contains all of these items.

| Item | What you use it for |
| --- | --- |
| `Assets`, `Packages` and `ProjectSettings` | Open the existing project in Unity Hub. |
| `requirements-arm64.txt` | Install the pinned Windows Arm64 Python packages. |
| `train.py` | Train and replay your own policy. |
| `compare.py` and `models` | Test the two policies supplied with the sample. |

Open PowerShell in that folder. Keep this window open so the variables you set remain available on the following pages.

## Prepare Python and PyTorch

Use [Python 3.13 for Windows Arm64](https://www.python.org/downloads/windows/). Make sure the `python` command starts that interpreter. Create a [virtual environment](https://docs.python.org/3.13/library/venv.html) to keep the training packages separate from your other projects. The requirements file selects the PyTorch CPU wheel for this Python version and architecture.

```powershell
python -m venv .venv
$py = ".\.venv\Scripts\python.exe"
& $py -m pip install --only-binary=:all: --require-hashes -r .\requirements-arm64.txt
& $py -c "import platform, torch; print(platform.machine(), torch.__version__)"
```

Check the final line of the output.

```output
ARM64 2.15.0+cpu
```

The reference runs used Arm64 Python 3.13.17 and PyTorch 2.15.0+cpu. This version check helps you spot setup problems early. Later, the trainer checks the running Python process and the machine types of the executable files.

## What you have learned

You identified the simulator, trainer and comparison files. Next, build the Unity application that the trainer will control.
