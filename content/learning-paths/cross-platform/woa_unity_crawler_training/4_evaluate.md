---
title: Test your robot and compare two policy sizes
description: Replay your initial and final checkpoints, measure distance on 50 matched goals and interpret the results for two supplied models.
weight: 5
draft: true
layout: learningpathall
---

## Resume a previous training run

If you still have the training PowerShell window open, skip to [Watch your policy twice](#watch-your-policy-twice).

Otherwise, open PowerShell in the folder containing `train.py`. In File Explorer, open `runs` and find your training folder. It contains `initial.pt`, `policy-150.pt` and `summary.json`. Run this line by itself and enter only the folder name, such as `small-20261223-184115`. Use the name from your PC.

```powershell
$run = (Read-Host 'Training folder name under runs').Trim()
```

Restore the paths and read the model size from the training report.

```powershell
$py = ".\.venv\Scripts\python.exe"
$player = ".\Build-Crawler-ARM64\CrawlerTutorial.exe"
$folder = ".\runs\$run"
$training = Get-Content -LiteralPath "$folder\summary.json" -Raw -ErrorAction Stop | ConvertFrom-Json
$model = $training.model
foreach ($file in @($py, $player, "$folder\initial.pt", "$folder\policy-150.pt")) {
    if (!(Test-Path -LiteralPath $file -PathType Leaf)) { throw "Missing file $file" }
}
if (!$training.clean_exit -or $training.transitions -ne 96000 -or $model -notin 'small','large') {
    throw 'Select a completed training run with 150 updates.'
}
$training | Select-Object model, seed, transitions, clean_exit
```

Check the model name, `96000` transitions and a clean exit. If the report or a checkpoint is missing, select the original training folder. If Python or the Player is missing, repeat the corresponding setup or build step.

## Watch your policy twice

In the same PowerShell window, load the two checkpoints from your training folder. Keep `$model` set to the network size you trained. A small network cannot load the weights of the large one.

```powershell
$before = "$folder\initial.pt"
$after = "$folder\policy-150.pt"
& $py -B .\train.py --player $player --model $model --compare $before --eval $after --watch
```

The Unity Player runs the comparison once. It shows **01 Before training** first, then **02 After PPO training**. Both attempts use the same goal with exploration turned off. Compare **Goal distance** at decision 64 in each attempt.

The window closes automatically after the second attempt. To replay the comparison without retraining, run the same `--watch` command again in the same PowerShell window.

The Unity window shows the first of ten arenas. The terminal reports the mean distance across all ten, so the two distances can differ. The two camera captures below show the first arena from a small-model replay without the control panel. Use the green cube as a fixed reference point.

![In the Unity view, the untrained Crawler finishes on the left, close to its starting point and far from the green cube on the right.#center](images/before-training.png "Initial weights • 12.00 units remaining after 64 decisions")

![In the same Unity arena, the trained Crawler finishes beside the green cube on the right. Its body has crossed most of the initial gap.#center](images/after-training.png "After 150 updates • 1.88 units remaining after 64 decisions")

## Test your own checkpoints on 50 goals

Run the following block as a single command, including the braces. One replay can be misleading. Test the same two policies on five sets of ten goal placements. The placement seeds differ from those used during training and periodic evaluation. Each pair starts with the same goal for both policies.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $test = "test-$run-$([guid]::NewGuid().ToString('N'))"
    & $py -B .\train.py --player $player --model $model --compare $before --eval $after --run $test
    if ($LASTEXITCODE -ne 0) { throw "Evaluation failed (exit $LASTEXITCODE)." }

    $result = Get-Content ".\runs\$test\summary.json" -Raw | ConvertFrom-Json
    if (!$result.clean_exit -or $result.baseline.n -ne 50 -or $result.trained.n -ne 50) {
        throw 'Expected a clean exit and 50 trials for each checkpoint.'
    }
    if (!$training.initial_actor -or !$training.final_actor -or
        $training.initial_actor -ne $result.baseline_actor -or
        $training.final_actor -ne $result.final_actor) {
        throw 'The checkpoints do not match this training run.'
    }
    $result.baseline, $result.trained | Format-Table n, mean_remaining, within_two
}
```

Each evaluation creates a new folder under `runs`. Look for five lines that start with the seeds `71501` through `71505`. Here is an example from a large-model run on Windows on Arm.

```output
71501 -0.00715713482350111 10.448768615722656
71502 -0.004246425814926624 10.376309394836426
71503 -0.006071281619369984 10.409135818481445
71504 -0.004460430238395929 10.541268348693848
71505 -0.005609035491943359 10.648298263549805
```

Read each line from left to right. The first number is the **seed** that selects ten goals. The next two numbers show the **mean progress before training** and **mean progress after training** on those same goals.

Progress measures how much closer the robot got to its goal. A negative value means it finished farther away on average. For seed `71501`, the trained robots closed the gap by about 10.45 of the initial 12 Unity units, leaving about 1.55 units on average.

PowerShell displays the final table only after the evaluation exits successfully, both checkpoints match your training report and each checkpoint has 50 trials. The first row uses the initial weights and the second uses the trained weights. Look for the example that matches your selected model. Your values may differ.

**Small model**

```output
 n mean_remaining within_two
 - -------------- ----------
50          12.00          0
50           1.75         35
```

**Large model**

```output
 n     mean_remaining within_two
 -     -------------- ----------
50 12.005508861541749          0
50  1.515244216918946         36
```

Across all 50 goals, look for a **lower** `mean_remaining` (average distance left) and a **higher** `within_two` (number of trials that ended within two Unity units of the goal). The robot can meet this threshold without touching the cube.

In the large-model example, the average distance left fell from 12.01 to 1.52 units. The trained robot finished within two units on **36 of 50 goals (72%)**, up from 0 of 50 before training.

## Compare the supplied small and large policies

You have just tested your own work. Now use `compare.py` to evaluate the two supplied checkpoint pairs in `models\small` and `models\large`. You can make this comparison even if you trained only one network.

```powershell
& $py -B .\compare.py --player $player
```

The script prints the path to a JSON report in `runs`. Here are the results from the local sample. Each model trained once with seed 241 for 150 updates on the same Windows on Arm PC. PyTorch used [one CPU thread for tensor operations](https://docs.pytorch.org/docs/stable/generated/torch.set_num_threads.html). The simulation gave each robot 64 decisions and a target 12 units away, within 10 degrees of straight ahead.

| Policy | Trainable parameters | Recorded training time | Mean final distance | Within two units |
| --- | ---: | ---: | ---: | ---: |
| Small | 20,137 | 36.1 s | 1.75 | 35 of 50 |
| Large | 1,095,209 | 99.0 s | 1.52 | 36 of 50 |

The script measures distance again each time you run it. It reads training times from the supplied reports, so these times stay the same even when you train your own model. They include starting the Player, periodic evaluation and saving checkpoints. They exclude Python imports. To find the time for your own run, read `seconds` in its `summary.json`. Treat these times as examples from individual runs.

## Did the two policies succeed on the same goals?

The totals differ by just one. To check whether both policies succeeded on the same goals, open the supplied `models\small\test.json` and `models\large\test.json`. In each report, find the first entry in `pairs` with seed `71501`. Compare the first number in `trained.per_arena` for each model. These values measure progress. A value of 10 or more means the robot finished within two units.

For that first arena, progress was 10.12 for the small policy and 10.55 for the large policy. Both reached the threshold. Match the remaining entries by seed and position in the array to see where the outcomes differ.

In the recorded comparison, both policies met the threshold on 22 goals. Only the small policy met it on 13, only the large policy on 14, and neither on one. That makes **27 goals where the outcomes differed**, even though the totals were close.

These 50 trials test two fixed policies on different goals. They cannot establish that a larger network generally learns better. To explore variation across training runs, change the training seed and keep the evaluation goals fixed. The seed affects the starting weights, exploration, batch order and training goals. You cannot attribute a change in the score to the starting weights alone.

## What you have learned

On a single Windows on Arm PC, you simulated the robot in Unity, trained its controller with PyTorch and reloaded the saved weights to see how the robot moved. You then tested the controller on 50 goals and compared two network sizes. Looking at individual goals showed how two policies with similar totals can succeed on different targets.

To try the optional reward shaping experiment, keep this PowerShell window open. You will use your own trained checkpoint as the baseline.
