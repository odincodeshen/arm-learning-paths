---
title: Experiment with reward shaping (optional)
description: Change the upright bonus in Unity, retrain on Windows on Arm, compare two policies on 50 goals and replay both on the same target.
weight: 6
draft: true
layout: learningpathall
---

## Would a larger bonus keep the Crawler more upright?

With Unity and PyTorch running on the same Windows on Arm PC, you can change how the simulator rewards a movement, retrain the controller and watch how the robot responds. Changing the feedback a robot receives to encourage a behavior is called **reward shaping**.

In this optional experiment, keep your trained policy as a baseline and train a second policy with a larger bonus for staying upright.

With the original weight, a robot that stays fully upright for all 64 decisions earns up to `64 × 0.015 = 0.96` in upright bonuses. Raising the weight to `0.1` increases that maximum to `6.4`. Before you try it, predict whether the robot will stay more upright and whether it will finish closer to the cube.

## Keep your original checkpoint

In the project PowerShell window, keep `$folder` from the training page. If you reopened PowerShell, start in the folder containing `train.py`. Run `$folder = ".\runs\YOUR-RUN"`, replacing `YOUR-RUN` with the name of your original training folder. Choose the folder that contains both `policy-150.pt` and `summary.json`.

Run this block before editing Unity. It checks the original checkpoint and defines a function you will reuse for the second run. The training report records the mean return before training. Subtracting mean progress leaves the upright bonus, which should equal `64 × weight × mean_upright`.

```powershell
$py = ".\.venv\Scripts\python.exe"
$player = ".\Build-Crawler-ARM64\CrawlerTutorial.exe"
$config = $null
function Get-CrawlerTrainingReport($path, $weight) {
    $report = Get-Content -LiteralPath "$path\summary.json" -Raw -ErrorAction Stop | ConvertFrom-Json
    $start = $report.before
    if (!$report.clean_exit -or $report.transitions -ne 96000 -or $report.horizon -ne 64 -or
        !$report.initial_actor -or !$report.final_actor -or $report.model -notin 'small','large' -or
        $null -eq $report.seed -or !(Test-Path -LiteralPath "$path\policy-150.pt" -PathType Leaf)) {
        throw "Select a complete training run in $path."
    }
    if ($null -eq $start.mean_return -or $null -eq $start.mean_progress -or
        $null -eq $start.mean_upright -or $start.mean_upright -le 0) {
        throw "Missing initial evaluation in $path."
    }
    $bonus = $start.mean_return - $start.mean_progress
    if ([math]::Abs($bonus - 64 * $weight * $start.mean_upright) -gt 0.001) {
        throw "Expected upright weight $weight in $path. Check the run folder and Player build."
    }
    return $report
}
$config = Get-CrawlerTrainingReport $folder 0.015
$config | Select-Object model, seed, transitions, clean_exit
```

Check for your chosen model, the original seed (default `241`), `96000` transitions and a clean exit. If the weight check fails, select the run you trained with `0.015f` and repeat the block. Keep this PowerShell window open.

## Change one line and rebuild the Player

1. Close the Player and exit Play Mode in Unity. Open `Assets/CrawlerDemo/PpoBridge.cs` and find `public void Score()`.
2. In the line that assigns `reward`, replace only `0.015f` with `0.1f`. Save the file.

The edited line should look like this.

```csharp
reward = next-progress + 0.1f*upright;
```

Return to Unity, wait for compilation to finish and select **Tools > Crawler > Build ARM64**. Wait for a **new** `CRAWLER_ARM64_BUILD_COMPLETE` message in the Console before starting training. If you start too soon, the entire run can use the old weight even if the build finishes during training. Leave the Player closed.

Rebuilding changes how Unity scores each action. Replaying a saved policy uses its existing weights. To learn from the new scores, train again.

## Train one new policy

Run this block in the same PowerShell window. It reuses the model size and seed, starts from random weights and saves the new checkpoints in a separate folder.

```powershell
$variant = "upright-010-$([guid]::NewGuid().ToString('N'))"
& $py -B -u .\train.py --player $player --model $config.model --seed $config.seed --updates 150 --run $variant
if ($LASTEXITCODE -ne 0) { throw 'Training failed. Check the new run folder.' }
```

Wait for `Complete`. Keep the window open so you can use `$variant` in the comparison.

## Compare two trained policies

Run the entire block, including the braces. Both checkpoints come from update 150. Check that the new run used the larger bonus, started with the same actor and ended with a different actor.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $config = Get-CrawlerTrainingReport $folder 0.015
    $new = Get-CrawlerTrainingReport ".\runs\$variant" 0.1
    if ($new.model -ne $config.model -or $new.seed -ne $config.seed -or
        $new.initial_actor -ne $config.initial_actor) {
        throw 'Check that both runs used the same model, seed and starting weights.'
    }
    if ($new.final_actor -eq $config.final_actor) {
        throw 'The final actors are identical. Check the run folders before comparing policies.'
    }
    $original = "$folder\policy-150.pt"
    $changed = ".\runs\$variant\policy-150.pt"
    $pair = "compare-$([guid]::NewGuid().ToString('N'))"
    $log = & $py -B .\train.py --player $player --model $config.model --compare $original --eval $changed --run $pair
    if ($LASTEXITCODE -ne 0) { throw 'Evaluation failed.' }
    $r = Get-Content ".\runs\$pair\summary.json" -Raw | ConvertFrom-Json
    if (!$r.clean_exit -or $r.baseline.n -ne 50 -or $r.trained.n -ne 50 -or
        $r.baseline_actor -eq $r.final_actor -or
        $r.baseline_actor -ne $config.final_actor -or $r.final_actor -ne $new.final_actor) {
        throw 'Check the two checkpoints and the number of trials.'
    }
    $log | Where-Object { $_ -match 'mean distance' }
    foreach ($key in 'baseline','trained') {
        $up = $r.pairs | ForEach-Object { $_.$key.mean_upright }
        $mean = ($up | Measure-Object -Average).Average
        "$key upright = $([math]::Round($mean, 4))"
    }
}
```

Scores appear only after both checkpoints pass the checks. For a weight mismatch, check the selected folder and rebuild the Player with the intended weight before retraining. Identical actors cannot show the effect of a policy change.

Both policies have completed 150 updates. Here, `baseline` means the policy trained with `0.015` and `trained` means the policy trained with `0.1`. The upright score averages the body's vertical alignment over 64 decisions and 50 trials. A fully upright body scores 1.

**Small model, training seed 241**

```output
  baseline  mean distance 1.75   within 2 units 35/50
   trained  mean distance 2.98   within 2 units 10/50
baseline upright = 0.9538
trained upright = 0.9498
```

**Large model, training seed 241**

```output
  baseline  mean distance 1.55   within 2 units 34/50
   trained  mean distance 6.01   within 2 units 0/50
baseline upright = 0.9116
trained upright = 0.9151
```

Did the larger bonus help? In the large-model run, the mean upright score rose slightly, from 0.9116 to 0.9151. Yet the robot finished within two units of the goal on **0 of 50 trials**, down from **34 of 50 (68%)**. In the small-model run, both the upright score and the number of finishes within two units fell. Compare these measures directly because changing the bonus also changes the scale of the total reward.

The same large policy finished within two units on 36 of 50 trials on the previous page and 34 of 50 here. It ran second there and first here. Two trials in the first group of ten goals went from inside to outside the two-unit threshold. Use the results from the same comparison when you assess the effect of the bonus.

## Replay both policies on the same goal

After the comparison succeeds, keep the same PowerShell window open. Run this block to load both saved policies without retraining. It uses the original folder in `$folder` and the new run name in `$variant`.

```powershell
$original = "$folder\policy-150.pt"
$changed = ".\runs\$variant\policy-150.pt"
& $py -B .\train.py --player $player --model $config.model --compare $original --eval $changed --watch
if ($LASTEXITCODE -ne 0) { throw 'Replay failed.' }
```

The Player reuses the labels from the earlier replay. **Both robots are trained.** Use the episode number to identify the upright weight.

| Player label | Upright weight | Checkpoint |
| --- | ---: | --- |
| **01 Before training** | 0.015 | `$original` |
| **02 After PPO training** | 0.1 | `$changed` |

Watch the gap between the robot and the green cube. At decision 64, read **Goal distance** for each policy. Which one finishes within two units? The window closes after the second episode. Run the block again to replay the pair.

The replay automatically uses `71501`, the first of five **evaluation seeds**. Unity uses this number to generate the same ten target positions for both policies. The full 50-goal test uses seeds `71501` through `71505`. The training seed (`241` in this example) controls how the policy learns.

These camera captures show the first robot in the large-model replay. The terminal reports the mean distance across all ten robots, so it can differ from the distance on screen.

![The robot trained with the smaller upright bonus finishes close to the green cube, which partly obscures its body.#center](images/upright-0015.png "01 • Upright weight 0.015 • 1.43 units remaining at decision 64")

![The robot trained with the larger upright bonus finishes well short of the same green cube.#center](images/upright-010.png "02 • Upright weight 0.1 • 6.24 units remaining at decision 64")

For this goal, only the first policy finished within two units. Use the 50-goal results to check whether the pattern holds across other targets. A single final frame cannot show how upright the robot stayed throughout the episode.

## Check whether the result depends on the seed

On a Windows on Arm PC, we trained the small network for 150 updates with each combination of three weights and three training seeds. We tested each policy on the same 50 goals. Each seed column counts finishes within two units. The last two columns average all 150 trials for that weight.

| Upright weight | Seed 241 | Seed 242 | Seed 243 | Mean distance | Mean upright |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0 | 1/50 | 31/50 | 4/50 | 2.919 | 0.9361 |
| 0.015 | 35/50 | 2/50 | 27/50 | 2.385 | 0.9532 |
| 0.1 | 10/50 | 0/50 | 0/50 | 5.936 | 0.9411 |

The largest bonus did not produce the highest average upright score. Look at the first two rows. With seed 241, the default weight beat zero by 34 finishes. With seed 242, zero beat the default by 29. Testing 50 goals measures how one policy handles different targets. It takes separate training runs to see how sensitive learning is to the seed. Three seeds cannot establish a universally best weight.

## Restore the original reward

Change `0.1f` back to `0.015f` in `Score()`, save the file and select **Tools > Crawler > Build ARM64** again after compilation. Wait for the build confirmation. This restores the original scoring rule for future runs. Both sets of checkpoints remain in `runs`.

## What you have learned

You changed one reward term in Unity, retrained the controller on the Arm CPU and replayed both policies on the same goal. Across 50 trials, the large model in the reference experiment stayed slightly more upright on average but finished farther from the target.

To try another experiment on your Windows on Arm PC, change one training parameter at a time and test both policies on the same 50 goals.
