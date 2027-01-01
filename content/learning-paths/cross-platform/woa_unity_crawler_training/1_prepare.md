---
title: Prepare the Crawler project and Arm64 Python
description: Get the Unity training sample and prepare a CPU build of PyTorch on Windows on Arm.
weight: 2
draft: true
layout: learningpathall
---

## Give the robot a goal

A four-legged robot starts 12 Unity units from a green cube. It has 64 decisions to get closer. You give it a reward for making progress and let it learn how to move its legs. At the end, you can run the same test with the weights it started with and the weights it learned.

You can simulate the robot, train its controller and test what it learned on a single [Windows on Arm](https://learn.microsoft.com/en-us/windows/arm/overview) PC. [Unity](https://unity.com/) simulates the robot's movements. [PyTorch](https://pytorch.org/) uses the rewards from Unity to train a **policy** on the Arm CPU. For this exercise, you don't need a separate training server or a dedicated GPU for training.

A policy turns observations about the robot and its surroundings into joint commands. You can choose a small or large network. You only need to train one to complete this exercise.

The sample uses the robot, joint controls and scene assets from [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents). It adds a C# training interface and a Python trainer. You can start here without completing another Learning Path or installing the ML-Agents Python trainer.

Allow about 45 minutes for the main exercise with Unity and Python already installed. The optional reward shaping experiment adds a second training run and two Player builds.

## Open the training project

[Download the Crawler training project (ZIP)](https://github.com/odincodeshen/unity_woa_crawler_training/archive/703275b518b54158cedf86acbb4c3403fe3b7f5d.zip) and extract it to a short, writable path on your PC. The archive contains the [tested GitHub revision](https://github.com/odincodeshen/unity_woa_crawler_training/tree/703275b518b54158cedf86acbb4c3403fe3b7f5d). Open the extracted project folder and check that both `models\small` and `models\large` are present.

In File Explorer, locate the folder that contains all of these items.

| Item | What you use it for |
| --- | --- |
| `Assets`, `Packages` and `ProjectSettings` | Open the existing project in Unity Hub. |
| `requirements-arm64.txt` | Install the pinned Windows Arm64 Python packages. |
| `train.py` | Train and replay your own policy. |
| `compare.py` and `models` | Test the two policies supplied with the sample. |

In File Explorer, click the address bar of that folder, type `powershell` and press **Enter**. Run each block separately and check its result before continuing.

## Check for a project environment

The project uses Python 3.13 for Windows Arm64. First, check whether this project already has its own Python executable. The `$py` variable stores its path.

```powershell
$py = ".\.venv\Scripts\python.exe"
Test-Path -LiteralPath $py -PathType Leaf
```

- **True** — You already have a project environment. Skip to [Verify PyTorch](#verify-pytorch) in this PowerShell window. You can use `$py` even if the system-wide `python` command opens the Microsoft Store.
- **False** — This is the expected result for a freshly extracted project. Continue with the first-time setup.

## First-time setup

### Select Python 3.13 for Windows Arm64

If you need Python, choose the **Windows installer (ARM64)** for a 3.13 release on the [Python downloads page](https://www.python.org/downloads/windows/). Note the installation folder. In File Explorer, locate `python.exe` in that folder and select **Copy as path**.

Run this line by itself. At the prompt, paste the path and press **Enter**. PowerShell removes any surrounding double quotes. If you already use the `python` command for Arm64 Python 3.13, you can enter `python` instead.

```powershell
$python = (Read-Host 'Python 3.13 Arm64 executable').Trim().Trim('"')
```

Check the interpreter you selected. The `&` operator runs the executable stored in `$python`.

```powershell
& $python -c "import sys, sysconfig; print(sys.version.split()[0], sysconfig.get_platform())"
```

Look for `3.13.x` and `win-arm64`. The patch version can differ. The reference PC reported the following values.

```output
3.13.17 win-arm64
```

If you see `Python was not found`, the Microsoft Store opens, or the version or platform differs, repeat the prompt with the full path to your Arm64 Python 3.13 executable. Continue only when both values match.

### Create the virtual environment

Use the interpreter you just checked to create a [virtual environment](https://docs.python.org/3.13/library/venv.html) in the project folder. Check that the executable now exists at the path you saved in `$py`.

```powershell
& $python -m venv .venv
Test-Path -LiteralPath $py -PathType Leaf
```

Continue only if the command finishes without errors and prints `True`. If it fails, check the interpreter and make sure you can write to the project folder.

### Install PyTorch

Install the pinned packages with the virtual environment's Python.

```powershell
& $py -m pip install --only-binary=:all: --require-hashes -r .\requirements-arm64.txt
```

## Verify PyTorch

Check the project's Python version, platform and PyTorch version together.

```powershell
& $py -c "import sys, sysconfig, torch; print(sys.version.split()[0], sysconfig.get_platform(), torch.__version__)"
```

The reference environment printed the following line. The Python patch version can differ.

```output
3.13.17 win-arm64 2.15.0+cpu
```

If Python reports `No module named 'torch'`, run [Install PyTorch](#install-pytorch) and repeat this check. If the project interpreter fails to start or uses a different Python version or architecture, extract a fresh copy of the project into a separate folder and follow the first-time setup there.

Once the check passes, keep this PowerShell window open while you build the Unity Player.

## What you have learned

You identified the simulator, trainer and comparison files and verified that your Arm64 Python environment can load PyTorch. Next, build the Unity Player that the trainer will control.
