---
title: Run the five-target course and inspect a turn
description: Follow the Crawler through a change of direction and connect its observations and actions to the motion that Unity simulates.
weight: 3
draft: true
layout: learningpathall
---

## Start a five-target episode

An **episode** is one attempt. The Crawler starts with a random target when you enter Play Mode. Starting a course replaces that attempt. The Crawler then has to reach all five targets in a single episode.

<!-- VERIFY: Reproduce this manual Editor sequence at 15 units and 0 degrees. Record the panel, first turn, view switch and terminal result. The demonstration used an automated start. -->
**Manual walkthrough pending.** In the Unity Editor on your Windows on Arm device, try the same course as the recording.

1. Press **Play** and select the **Game** tab.
2. In **Route setup**, use the **Distance per leg** slider to select **15**. Leave **Bearing** at **0°**.
3. Select **Start 5 targets**. Watch the first contact with the cube. Press **P** to pause as the target changes position.
4. Press **M** to switch to the overhead view. Compare the solid blue trail with the dashed green line. Press **P** to resume.

![At one of five contacts the green cube has moved to the right. The blue trail curves beyond the first corner before the robot turns back toward the dashed route.#center](images/first-turn.png "The first change of direction in the 15-unit recording")

The [episode controller](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/Assets/CrawlerDemo/CrawlerEpisodeController.cs) moves the cube on contact. It keeps the same robot and policy running between targets. The dashed line connects the target positions. The blue line traces the body, so a foot can reach the cube while the body is still some distance away.

## How does the robot choose its next step?

The project sets the next target. The policy decides how to move the joints. Look at the **Pretrained policy** panel as the Crawler turns. Its bars show the most recent commands sent to the robot.

| Part of the control loop | What happens at the turn |
|---|---|
| Observe | The agent supplies 32 values, including the target's relative position, motion, and contact information. Moving the cube changes the next observation. |
| Infer | The CPU evaluates the pretrained `Crawler.onnx` model and produces 20 continuous actions. |
| Act | The first 12 values set target rotations. The remaining eight set drive strengths, one per joint. |
| Simulate | Unity updates the body and legs under gravity and contact forces. The agent observes the new state for its next decision. |

Why are there 12 rotation commands for eight joints? Each upper leg uses two rotation values and each lower leg uses one. Across four legs, that gives four sets of three. You can follow the mapping in [CrawlerAgent.cs](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/Assets/ML-Agents/Examples/Crawler/Scripts/CrawlerAgent.cs) in `CollectObservations` and `OnActionReceived`.

A different action after the turn shows a response to new inputs. The policy weights stay fixed throughout the run.

## Read the outcome

The **Reached** counter tracks contacts. **SUCCESS** at **5 / 5** completes the course. A body or upper-leg contact with the floor ends the episode with **FAILED**. Each target allows 30 simulated seconds before **TIMEOUT**. The application freezes at the result so you can inspect it.

<!-- VERIFY: Confirm manual Repeat route and Edit route behavior, including the change from 15 to 25 units. -->
**Optional exercise pending verification.** After the episode ends, press **N** to repeat it. Then use **Edit route** to change the distance to **25**, keep the bearing at **0°**, and select **Start 5 targets**. Press **M** if you need the overhead view. At which corner does the blue path stray farthest from the green line?

![In an overhead view the blue body trail loops beyond the top corner of the dashed green path. The largest turn is easier to spot from above than from behind the robot.#center](images/five-target-route.png "A separate automated five-target run with 25 units per leg")

The [recorded route report](https://github.com/odincodeshen/unity_woa_crawler_inference/blob/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893/docs/evidence/routes.json) shows five contacts and the same ML-Agents episode count at the start and finish of that challenge. The initial orientation can vary, so use your own trail to answer the question.

## What you have learned

You can explain why the robot steers after a target change and why a curved path can still reach every goal. Next, build the scene for native ARM64 Windows execution.
