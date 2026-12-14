---
title: Run and understand the robot simulation
description: Operate the workcell and relate the visible transfer to waypoint control, inverse kinematics, and cargo physics.
weight: 3
draft: true
layout: learningpathall
---

## Run the default transfer

**Draft — validation pending:** Replay the GUI procedure and capture its result before treating these steps as verified tutorial instructions.

<!-- VERIFY: Run the downloaded revision in Editor Play Mode, leave the coordinates unchanged, observe every stage and record the final result. -->

In the Unity Editor on your WoA device:

1. Press **Play** and select the **Game** tab if necessary.
2. Identify the blue cargo, green destination, orange arm, and white gripper fingers.
3. Keep the default positions for your first run and select **Run verification**.
4. Watch the arm approach, pick up, carry, and release the cargo. Wait until the transfer finishes before changing settings.

The source defines these defaults:

| Object | X | Z |
|---|---:|---:|
| Blue cargo start | 2.0 | 0.0 |
| Green destination | -2.0 | -1.5 |

X and Z are the horizontal floor axes. In the current layout, the green destination sits to the left of the base in the default camera view.

**Expected observation, awaiting GUI validation:** The cargo finishes inside the green destination and the interface shows **Success: cargo placed in green zone**. The previous author self-test passed at these defaults; your run still needs its own result.

![The Unity robot approaches the blue cargo, carries it to the green destination on the left, releases it and finishes with a success message. Follow the sequence to recognize the transfer stages.#center](images/robot-transfer-demo.gif "Reference ARM64 recording of the default transfer")

This reference recording illustrates the default transfer. It comes from an earlier documentation build with automated start and frame capture; your own run still needs a fresh result report.

## Connect the motion to the controller

The behavior is implemented in [Workcell.cs at the tutorial revision](https://github.com/odincodeshen/unity_woa_robot_workcell/blob/01cc626894ca7d1bc84cecd68ed203d11192ed9f/Assets/Workcell.cs). The following description comes from that source.

```mermaid
flowchart LR
    A[Cargo and destination] --> B[Transfer state machine]
    B --> C[Tool waypoint]
    C --> D[Visual arm IK]
    B --> E[Release cargo]
    E --> F[Unity physics]
    F --> G[Verification report]
```

<!-- VERIFY: Check Mermaid rendering and accessibility in the selected Hugo repository. -->

The controller advances through eight stages:

| Stage | Visible action |
|---|---|
| Approach cargo | Move above the pickup position |
| Lower to cargo | Bring the gripper down |
| Close gripper | Check proximity and attach the cargo by script |
| Lift cargo | Raise the carried cargo |
| Move to destination | Carry it above the green zone |
| Lower cargo | Move down while leaving room for a drop |
| Release cargo | Return the cargo to dynamic physics |
| Retract and verify | Move the tool away and evaluate the transfer |

At each stage, the tool moves toward a waypoint using [Vector3.MoveTowards](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/vector3/movetowards). The code then solves a two-link inverse-kinematics configuration: it derives the elbow position from the shoulder, tool position, and link lengths, and places the visual arm segments accordingly.

During carrying, the cargo is kinematic and its position follows the tool by script. On release, its [Rigidbody](https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/rigidbody) becomes dynamic, allowing gravity and floor collisions to affect it. Watch that release transition: the carrying phase and the falling phase use different mechanisms.

This example uses visual arm positioning and scripted gripping. It does not model joint-motor torque or gripping through finger friction, and it does not use machine learning. Its controller is sufficient to exercise the scene, rendering, control loop, and cargo physics together.

## Explore the position controls

The source provides separate X/Z sliders for **Green: destination** and **Blue: cargo start position**. Position controls are disabled during a transfer. **Reset** restores cargo to its configured starting position and preserves the coordinates; it does not restore the original slider defaults.

<!-- VERIFY: Optional exercise. Select and record an exact changed position using the current slider UI, test reachability and run the transfer; do not promise PASS before collecting a fresh report. -->

**Optional exercise — verification pending:** After completing the default run, move only the green destination's X slider a small distance toward the base. Keep its Z coordinate and the blue cargo position unchanged. Record the displayed X/Z values, run another transfer, and compare the arm pose and final result with the default run. Restore the default layout by stopping and restarting Play Mode before continuing.

A coordinate within the slider range is not a guarantee of a valid transfer. The example does not perform collision-aware path planning or handle every reachability case.

## What you have learned

You can distinguish the state machine that selects actions, the IK that positions the visual arm, and the physics that acts after release. You can now package the same scene as a standalone ARM64 Windows application.
