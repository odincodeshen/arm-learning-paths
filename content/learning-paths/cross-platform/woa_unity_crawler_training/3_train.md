---
title: Train a policy from random weights
description: Choose a network size, collect 96,000 transitions and check that PyTorch updated the actor on an Arm CPU.
weight: 4
draft: true
layout: learningpathall
---

## How PPO uses the reward

The Crawler learns from the rewards you traced in Unity. In `train.py`, [Proximal Policy Optimization (PPO)](https://arxiv.org/abs/1707.06347) updates two networks. The **actor** selects movements and the **critic** estimates future rewards. When an action leads to a better outcome than the critic predicted, PPO encourages the actor to choose that action more often in similar situations. Clipping reduces the incentive for large policy changes in one update.

For another example of PPO in robotics, see [Train a Humanoid Locomotion Policy with Isaac Lab on DGX Spark](https://learn.arm.com/learning-paths/laptops-and-desktops/dgx_spark_isaac_robotics/4_isaac_rfl/). That example explains how to collect experience and tune PPO settings for a walking robot. You can continue here with Unity and PyTorch on Windows on Arm without installing Isaac Lab.

## Check the training files in PowerShell

Return to the PowerShell window where you installed PyTorch. If you closed it, open the folder containing `train.py` in File Explorer, type `powershell` in the address bar and press **Enter**.

Run this block even if you kept the original window open. It sets `$py` to the Python executable in your virtual environment and `$player` to the Arm64 executable you built in Unity. Both paths start in the current folder.

```powershell
$py = ".\.venv\Scripts\python.exe"
$player = ".\Build-Crawler-ARM64\CrawlerTutorial.exe"
Test-Path -LiteralPath .\train.py -PathType Leaf
Test-Path -LiteralPath $py -PathType Leaf
Test-Path -LiteralPath $player -PathType Leaf
```

You should see one result for each file, in the same order.

```output
True
True
True
```

If any result is `False`, stop and correct the first missing file. Then run the block again.

| Result | What to check |
| --- | --- |
| First | Open PowerShell in the extracted folder that contains `train.py` and `Assets`. |
| Second | Repeat the virtual environment and PyTorch setup in that folder. |
| Third | In Unity, exit Play Mode and select **Tools > Crawler > Build ARM64**. Wait for `CRAWLER_ARM64_BUILD_COMPLETE`. |

## Choose one network

Start with `small` for your first run. To train the larger network instead, set `$model` to `'large'` in the next command block. Both networks receive the same 32 observations and control the same 20 actions.

| Model | Hidden layer widths | Trainable parameters |
| --- | --- | ---: |
| `small` | 96, 64 | 20,137 |
| `large` | 512, 512, 512 | 1,095,209 |

The actor and critic both use the hidden layer widths you choose. The parameter count includes both networks and the parameters that control exploration.

## Run 150 updates

After all three checks return `True`, run the following commands in the same PowerShell window. Leave the Player closed. The trainer starts it for you, initializes the weights randomly and saves checkpoints in `.\runs\$run`. The model name and timestamp identify each run.

Unity runs the physics simulation in the background without a graphics window. Follow the updates in PowerShell. You will see the robot move when you replay your checkpoints on the next page.

```powershell
$model = 'small'
$run = "$model-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
& $py -B -u .\train.py --player $player --model $model --updates 150 --run $run
```

Look for `Unity connected: 10 crawlers`. Each robot contributes 64 decisions per update. Together they produce 640 transitions, each recording an action and its outcome. After 150 updates you have 96,000 training transitions.

In `update`, the trainer makes four passes over each collection in batches of 128. PyTorch computes gradients at `loss.backward()` and updates the parameters at `opt.step()`.

## Read the training log

Here are four lines from one small-model run. Your values will differ.

```output
0 0 None eval 0.001310157822445035
30 19200 4.386423110961914 eval 5.30123233795166
60 38400 9.426569938659668 eval 10.068220138549805
150 96000 10.32580280303955 eval 10.407879829406738
```

The first two columns are the update and total training transitions. The third gives mean progress while exploring. At update zero, no training data exists yet. Every ten updates the trainer saves weights and tests the policy without exploration. Lines with `eval None` have no separate evaluation.

**Progress is the reduction in distance.** Higher is better. An evaluation value of 10 means the robot finished two units from a goal that started 12 units away, on average.

![The small policy gains ground between updates 20 and 50, then fluctuates near ten units of progress. The large policy also fluctuates before reaching a similar final value.#center](images/training-progress.svg "Mean progress on the same ten evaluation goals at each checkpoint")

The small policy dropped from 10.07 at update 60 to 8.88 at update 70. A single checkpoint can look worse even as the policy improves over the full run. The chart uses periodic evaluation data. You will test different goals on the next page.

## Check native execution and changed weights

Wait for `Complete`. If the trainer exits earlier, inspect the terminal error and look for `player.log` in the run folder. Use the same PowerShell window to open the report.

```powershell
$folder = ".\runs\$run"
$training = Get-Content "$folder\summary.json" -Raw | ConvertFrom-Json
$training | Select-Object machine, device, emulated, model, transitions, clean_exit
$training.initial_actor -ne $training.final_actor
```

Check for `ARM64`, `cpu`, `False` for emulation, your chosen model, 96,000 transitions and a clean exit. The trainer checks the Python process and the Arm64 machine type of Python, `torch_cpu.dll` and the Unity executable. The Player also reports its architecture in `player.log`.

The last expression compares fingerprints of the actor weights. A result of `True` means the weights changed. Keep `initial.pt` and `policy-150.pt` from this run together.

## What you have learned

You collected experience and checked that training changed the actor. Next, replay the two checkpoints to see whether those changes helped the robot move closer to its goal.
