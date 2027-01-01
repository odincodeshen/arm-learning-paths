---
title: Experiment with reward shaping (optional)
description: Change the upright bonus in Unity, retrain one policy on Windows on Arm and compare both controllers on the same 50 goals.
weight: 6
draft: true
layout: learningpathall
---

## Would a larger bonus keep the Crawler more upright?

For this optional experiment, use your trained policy as a baseline and train one more policy with a larger upright bonus. Changing the feedback a robot receives to encourage a behavior is called **reward shaping**.

With the original weight, a robot that stays fully upright for all 64 decisions earns up to `64 × 0.015 = 0.96` in upright bonuses. Raising the weight to `0.1` increases that maximum to `6.4`. Before you try it, predict whether the robot will stay more upright and whether it will finish closer to the cube.

## Keep your original checkpoint

In the project PowerShell window, keep `$folder` from the training page. If you reopened PowerShell, start in the folder containing `train.py`. Run `$folder = ".\runs\YOUR-RUN"`, replacing `YOUR-RUN` with the name of your original training folder. Choose the folder that contains both `policy-150.pt` and `summary.json`.

Run this block to identify the original checkpoint and its training settings.

```powershell
$py = ".\.venv\Scripts\python.exe"
$player = ".\Build-Crawler-ARM64\CrawlerTutorial.exe"
$original = "$folder\policy-150.pt"
$config = Get-Content "$folder\summary.json" -Raw -ErrorAction Stop | ConvertFrom-Json
$config | Select-Object model, seed, transitions, clean_exit
Test-Path -LiteralPath $original -PathType Leaf
```

Check for your chosen model, the original seed (default `241`), `96000` transitions and a clean exit. The last line must print `True`. If any check fails, select the correct training folder before you continue.

## Change one line and rebuild the Player

1. Close the Player and exit Play Mode in Unity. Open `Assets/CrawlerDemo/PpoBridge.cs` and find `public void Score()`.
2. In the line that assigns `reward`, replace only `0.015f` with `0.1f`. Save the file.

The edited line should look like this.

```csharp
reward = next-progress + 0.1f*upright;
```

Return to Unity, wait for compilation to finish and select **Tools > Crawler > Build ARM64**. Wait for a new `CRAWLER_ARM64_BUILD_COMPLETE` message in the Console. Leave the Player closed.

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

Run the entire block, including the braces. Both checkpoints come from update 150. The script checks the starting weights, the new bonus and the two checkpoints. With the new weight, the total upright bonus over 64 decisions should equal `6.4 × mean_upright`.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $new = Get-Content ".\runs\$variant\summary.json" -Raw | ConvertFrom-Json
    if (!$new.clean_exit -or $new.transitions -ne 96000 -or
        !$config.initial_actor -or $new.initial_actor -ne $config.initial_actor) {
        throw 'Check the model, seed and completed training run.'
    }
    $bonus = $new.before.mean_return - $new.before.mean_progress
    if ([math]::Abs($bonus - 6.4 * $new.before.mean_upright) -gt 0.001) {
        throw 'Check the 0.1f edit, rebuild the Player and train again.'
    }
    $changed = ".\runs\$variant\policy-150.pt"
    $pair = "compare-$([guid]::NewGuid().ToString('N'))"
    & $py -B .\train.py --player $player --model $config.model --compare $original --eval $changed --run $pair
    if ($LASTEXITCODE -ne 0) { throw 'Evaluation failed.' }
    $r = Get-Content ".\runs\$pair\summary.json" -Raw | ConvertFrom-Json
    if (!$r.clean_exit -or $r.baseline.n -ne 50 -or $r.trained.n -ne 50 -or
        $r.baseline_actor -ne $config.final_actor -or $r.final_actor -ne $new.final_actor) {
        throw 'Check the two checkpoints and the number of trials.'
    }
    foreach ($key in 'baseline','trained') {
        $up = $r.pairs | ForEach-Object { $_.$key.mean_upright }
        $mean = ($up | Measure-Object -Average).Average
        "$key upright = $([math]::Round($mean, 4))"
    }
}
```

Here, `baseline` means the policy trained with `0.015` and `trained` means the policy trained with `0.1`. For the small model with seed 241, the reference run printed these results among the log messages.

```output
  baseline  mean distance 1.75   within 2 units 35/50
   trained  mean distance 2.98   within 2 units 10/50
baseline upright = 0.9538
trained upright = 0.9498
```

Did the larger bonus help? In this run, the robot finished farther away and stayed slightly less upright. The upright score averages the body's vertical alignment over 64 decisions and 50 trials. A fully upright body scores 1.

Compare distance, finishes within two units and upright scores. The bonus changes the scale of the total reward, so a higher total alone cannot tell you which robot walked better. Your results can differ. Even switching the order of the two checkpoints changed some individual distances in our tests.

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

You changed one reward term, trained a second controller and tested both on matched goals. You can now distinguish a change in the score from a change in the robot's behavior.
