---
title: Pretrained Crawler Policy Inference with Unity on RTX Spark (Windows on Arm)
description: Guide a four-legged Crawler through five targets in Unity, build a native ARM64 Player, and verify CPU inference and walking on Windows on Arm.
draft: true
cascade:
    draft: true
# VERIFY: Untimed estimate with Unity installed.
minutes_to_complete: 45
who_is_this_for: Windows developers who want to use a game engine to simulate a robot controlled by a pretrained reinforcement learning policy.
learning_objectives:
    - Run the supplied Unity Crawler project on Windows on Arm
    - Explain how the policy turns observations into joint commands as the Crawler changes direction
    - Build a native ARM64 Windows Player
    - Verify CPU inference and walking in a fresh report and distinguish these checks from reaching a goal
prerequisites:
    - A Windows on Arm device that meets the graphics requirements for Unity
    - Unity 6000.6.11f1 ARM64 Editor with Windows ARM64 Mono Player support
    - An appropriate Unity license activated on the device
    - Familiarity with File Explorer and basic PowerShell commands
author: Odin Shen
generate_summary_faq: true
rerun_summary: false
rerun_faqs: false
shared_path: true
shared_between:
    - laptops-and-desktops
    - automotive
# VERIFY: Review proposed classification in the author workspace before publication.
skilllevels: ""
subjects: ""
armips:
    - Cortex-X
    - Cortex-A
tools_software_languages:
    - Unity
    - PowerShell
operatingsystems:
    - Windows
further_reading:
    - resource:
        title: Unity Crawler project at the tutorial revision
        link: https://github.com/odincodeshen/unity_woa_crawler_inference/tree/a5ca2c9b94e0a9557b8e51b3ead2a14dbd2ad893
        type: website
    - resource:
        title: Unity ML-Agents Toolkit
        link: https://github.com/Unity-Technologies/ml-agents
        type: website
    - resource:
        title: Unity 6.6 Windows build settings
        link: https://docs.unity.com/en-us/engine/6000.6/manual/platform-specific/windows/standalone-binaries
        type: documentation
    - resource:
        title: Windows on Arm documentation
        link: https://learn.microsoft.com/en-us/windows/arm/overview
        type: documentation
### FIXED, DO NOT MODIFY
# ================================================================================
weight: 1
layout: learningpathall
learning_path_main_page: "yes"
---
