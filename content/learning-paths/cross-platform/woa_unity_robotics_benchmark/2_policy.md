---
title: Understand shared policy and batched inference
description: Follow one Crawler and trace the path from 32 observations to 20 joint commands per robot.
weight: 3
draft: true
layout: learningpathall
---

## Follow one robot

<!-- VERIFY: Repeat the foreground keyboard sequence manually. The automated view test exercises the underlying camera and pause logic. -->
In File Explorer, open `Build-ARM64` and run `Demo-256.cmd`. Press **V** to follow robot 1. Watch it walk toward its green cube. After contact, the target moves to another position in that arena. Watch the robot turn, then compare it with a neighbor.

![A blue four-legged Crawler faces a green cube to its left. Nearby robots head toward different cubes in separate arenas.#center](images/follow.png "Following robot 1 lets you see its target change after contact.")

A **policy** maps observations to actions. Every robot uses the same weights in `Crawler.onnx`, a pretrained [ONNX](https://onnx.ai/) model. Each robot observes its own velocity, orientation, target position, and ground contact. Two robots can turn in opposite directions because they supply different inputs. A shared policy lets each robot react to its own target even when all robots request a decision together.

## Trace one decision round

**Sharing** determines which weights the robots use. **Batching** determines which requests the runtime processes together. For example, two groups of 128 robots could request actions at different times and still share one policy.

This project schedules the fleet together every fifth physics step. With all 256 robots requesting actions on one step, the input and output have the following logical shapes.

| Stage | One robot | 256 robots |
| --- | ---: | ---: |
| Input observations | 1 × 32 | 256 × 32 |
| Output actions | 1 × 20 | 256 × 20 |
| Joint targets and strengths | 12 + 8 | 3,072 + 2,048 |

Each input row belongs to one robot. [ML-Agents](https://github.com/Unity-Technologies/ml-agents) collects requests for the same model and device in a shared `ModelRunner`. The [Unity Inference Engine](https://docs.unity3d.com/Packages/com.unity.ai.inference@2.6/manual/index.html) runs the model on the CPU. ML-Agents routes each output row back to its requesting agent using an episode identifier. Unity applies the commands to eight joints per robot, then advances physics.

## Check the action mapping

Open [CrawlerAgent.cs](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/Assets/ML-Agents/Examples/Crawler/Scripts/CrawlerAgent.cs) and find `OnActionReceived`. Count the entries read from `continuousActions` in the calls to `SetJointTargetRotation`. Ignore the fixed zeros. Four upper joints use two values each, and four lower joints use one each. The remaining eight calls to `SetJointStrength` take one value each.

In [RobotCell.cs](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/Assets/Benchmark/RobotCell.cs), find `Period = 5`. In [FleetBenchmark.cs](https://github.com/odincodeshen/unity_woa_robotics_benchmark/blob/4af981f75213cb85eeebdc4457936da1183d9c6d/Assets/Benchmark/FleetBenchmark.cs), find `trial.batches++`. This counter records a scheduled decision round. The report cannot tell you the actual number of rows the inference engine processed in each call. Use the shapes above to estimate demand when every robot participates.

## Check your understanding

Suppose you double the fleet from 128 to 256 robots and keep the period at five physics steps. How many more decision rounds will Unity schedule per simulated second?

The number of rounds stays the same. The fleet supplies twice as many rows per round, so each scheduled round has twice as many robot decisions to compute.

## What you have learned

You can explain why 256 robots can share weights and still receive 256 different sets of actions. Next, change the fleet size while keeping this policy fixed.
