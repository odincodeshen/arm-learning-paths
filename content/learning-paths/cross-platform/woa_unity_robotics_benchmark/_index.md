---
title: Benchmark large-scale robot simulation with Unity on Windows on Arm
description: Measure how many Unity robots your Arm PC can simulate in real time. Check shared CPU inference, frame rates, and robot behavior across repeated runs.
draft: true
cascade:
    draft: true
minutes_to_complete: 35
who_is_this_for: Windows developers who want to find out how many robots one Arm PC can simulate in real time.
learning_objectives:
    - Check that a Unity Player runs on Arm64 with CPU inference
    - Trace how a shared policy turns a batch of observations into separate joint commands
    - Calculate real-time factor and decision throughput from a measured trial
    - Find the largest tested fleet that meets your real-time targets across repeated runs
prerequisites:
    - A Windows on Arm PC with Direct3D 12 graphics, Git, and PowerShell 7
    - Unity Hub and Unity 6000.6.11f1 Arm64 Editor with Windows Arm64 Mono Player support and an active Unity license
    - Basic familiarity with PowerShell and the Unity Editor
author: Odin Shen
generate_summary_faq: true
rerun_summary: false
rerun_faqs: false
shared_path: true
shared_between:
    - laptops-and-desktops
skilllevels: Advanced
subjects: AI/ML
armips:
    - Cortex-X
    - Cortex-A
tools_software_languages:
    - Unity
    - C#
    - PowerShell
operatingsystems:
    - Windows
further_reading:
    - resource:
        title: Unity robotics benchmark project
        link: https://github.com/odincodeshen/unity_woa_robotics_benchmark
        type: website
    - resource:
        title: Windows on Arm
        link: https://learn.microsoft.com/en-us/windows/arm/overview
        type: documentation
    - resource:
        title: Unity ML-Agents Toolkit
        link: https://github.com/Unity-Technologies/ml-agents
        type: website
    - resource:
        title: Unity Inference Engine
        link: https://docs.unity3d.com/Packages/com.unity.ai.inference@2.6/manual/index.html
        type: documentation
    - resource:
        title: Unity Crawler example and pretrained model
        link: https://github.com/Unity-Technologies/ml-agents/tree/4649106d09088a6135397e0f8ed7015ec600834a/Project/Assets/ML-Agents/Examples/Crawler
        type: website
weight: 1
layout: learningpathall
learning_path_main_page: "yes"
---
