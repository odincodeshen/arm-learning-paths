---
title: Deploy a Linux application to Xen guests on Arm Zena CSS FVP
description: Build and deploy an AArch64 vehicle-speed application to two Xen guests, then verify guest continuity and application recovery after a manual reboot on Arm Zena CSS FVP.
minutes_to_complete: 30
who_is_this_for: This Learning Path is for automotive Linux developers who want to validate an application across Xen guests on a virtual Arm platform.
learning_objectives:
  - Identify the management domain and two Linux guests in the Arm Zena CSS reference stack.
  - Build and check a statically linked AArch64 Linux executable.
  - Deploy the same executable to two Xen guests and verify its checksum in each guest.
  - Validate the three vehicle-speed readings and the application acknowledgment across the guest network.
  - Reboot the sender guest from Dom0, verify that the receiver guest heartbeat continues, and confirm that the speed exchange and ACK recover.
prerequisites:
  - Familiarity with Linux shell commands and SSH.
  - A working RD-Aspen CFG2 Virtualization build of [Arm Zena CSS v2.2.1](https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#virtualization-demo) and access to its Fixed Virtual Platform (FVP).
  - Follow the [software setup links](1_prepare_fvp.md#get-the-software) if you need the model, the reference stack, or the host tools.
  - An AArch64 Linux build host with Bash, Python 3, a C compiler, static C library, binutils, and OpenSSH client.
  - Access to the Dom0 console and authorized SSH access to both guests on a dedicated FVP lab instance.
author: Odin Shen
draft: true
generate_summary_faq: true
skilllevels: Introductory
subjects: Containers and Virtualization
armips:
  - Cortex-A
tools_software_languages:
  - Arm Zena CSS
  - FVP
  - Xen
  - GCC
  - C
  - Python
operatingsystems:
  - Linux
further_reading:
  - resource:
      title: Arm Zena CSS v2.2.1 Virtualization Demo
      link: https://arm-zena-css.docs.arm.com/en/v2.2.1/user_guide/reproduce.html#virtualization-demo
      type: documentation
  - resource:
      title: Yocto Project SDK overview
      link: https://docs.yoctoproject.org/sdk-manual/intro.html
      type: documentation
weight: 1
layout: learningpathall
learning_path_main_page: "yes"
---
