---
title: Train a quadruped robot with PyTorch and Unity on Windows on Arm
description: Train a four-legged robot from random weights on an Arm CPU, replay its actions in Unity, and compare two policy sizes on 50 goals.
draft: true
cascade:
    draft: true
minutes_to_complete: 45
who_is_this_for: Windows developers who want to train a robot in a physics simulator and test its behavior on the same Arm device.
learning_objectives:
    - Prepare an Arm64 Python environment and build a Windows Arm64 Unity Player
    - Trace how joint commands and rewards connect Unity to PyTorch
    - Train a policy from random weights and verify native CPU execution
    - Evaluate your saved policy and compare two network sizes on matched goals
    - Test how changing the upright reward affects movement in an optional experiment
prerequisites:
    - A Windows on Arm PC with graphics support for Unity
    - Unity Hub and Unity 6000.6.11f1 Arm64 Editor with Windows Arm64 Mono Player support and an active license
    - Arm64 Python 3.13 with pip and venv
    - Basic knowledge of Python and PowerShell
author: Odin Shen
generate_summary_faq: true
rerun_summary: false
rerun_faqs: false
# DECISION: Confirm category and metadata with the site maintainers.
shared_path: true
shared_between:
    - laptops-and-desktops
    - automotive
skilllevels: Advanced
subjects: AI/ML
armips:
    - Cortex-X
    - Cortex-A
tools_software_languages:
    - Unity
    - PyTorch
    - Python
    - PowerShell
operatingsystems:
    - Windows
further_reading:
    - resource:
        title: Windows on Arm
        link: https://learn.microsoft.com/en-us/windows/arm/overview
        type: documentation
    - resource:
        title: Unity ML-Agents Toolkit
        link: https://github.com/Unity-Technologies/ml-agents
        type: website
    - resource:
        title: PyTorch documentation
        link: https://docs.pytorch.org/docs/stable/
        type: documentation
    - resource:
        title: Proximal Policy Optimization Algorithms
        link: https://arxiv.org/abs/1707.06347
        type: website
### FIXED, DO NOT MODIFY
# ================================================================================
weight: 1
layout: learningpathall
learning_path_main_page: "yes"
---
