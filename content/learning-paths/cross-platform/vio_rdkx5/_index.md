---
title: Run and profile stereo visual-inertial odometry with VIMS on the D-Robotics RDK X5

description: Run VIMS stereo visual-inertial odometry on the RDK X5 with a prepared ROS 2 bag. View the trajectory in Foxglove, check its accuracy, and profile and tune CPU use.

minutes_to_complete: 180

who_is_this_for: This is an advanced topic for robotics software engineers and embedded Linux developers who know ROS 2 and want to run and measure a visual-inertial odometry workload on an Arm-based robotics developer board, the D-Robotics RDK X5.

learning_objectives:
    - Set up VIMS on an existing RDK X5 installation and run stereo VIO from a prepared ROS 2 bag.
    - View the estimated trajectory and tracked features in Foxglove and compare the trajectory with motion-capture ground truth.
    - Measure CPU use, memory, and pose output rate on the Arm Cortex-A55 and identify the feature-tracking bottleneck with `perf`.
    - Measure how reducing the input frame rate and feature count affects CPU use, dropped frames, and trajectory error.

prerequisites:
    - A D-Robotics RDK X5 with 8 GB of memory, RDK OS 3.5.0, and TogetheROS.Bot 2.5.2. You can use an existing compatible installation.
    - At least 5 GB of free storage on the RDK X5 and `sudo` access to set the CPU governor. The profiling steps use `perf`, `pidstat`, and `hrut_somstatus`.
    - A Linux, macOS, or Windows workstation that can run Foxglove Desktop, with Python 3.9 or later and `curl`, `ssh`, and `scp`.
    - Internet access on both systems and SSH access from the workstation to the RDK X5.
    - Basic familiarity with Linux and ROS 2 nodes, topics, and bags.

author:
    - Odin Shen

generate_summary_faq: false
rerun_summary: false
rerun_faqs: false

shared_path: true
shared_between:
    - automotive
    - embedded-and-microcontrollers

### Tags
skilllevels: Advanced
subjects: Performance and Architecture
armips:
    - Cortex-A
tools_software_languages:
    - ROS 2
    - TogetheROS.Bot
    - VIMS
    - OpenVINS
    - perf
    - Python
operatingsystems:
    - Linux

further_reading:
    - resource:
        title: VIMS user manual
        link: https://d-robotics.github.io/tros_vims_doc/
        type: documentation
    - resource:
        title: VIMS documentation source
        link: https://github.com/D-Robotics/tros_vims_doc
        type: website
    - resource:
        title: TogetheROS.Bot introduction
        link: https://developer.d-robotics.cc/rdk_doc/en/Robot_development/tros/
        type: documentation
    - resource:
        title: TUM visual-inertial dataset
        link: https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset
        type: website
    - resource:
        title: OpenVINS documentation
        link: https://docs.openvins.com/
        type: documentation

### FIXED, DO NOT MODIFY
# ================================================================================
weight: 1                       # _index.md always has weight of 1 to order correctly
layout: "learningpathall"       # All files under learning paths have this same wrapper
learning_path_main_page: "yes"  # This should be surfaced when looking for related content. Only set for _index.md of learning path content.
---

<!--
DRAFT (2026-10-30). Not reviewed.
- Title and objectives cover the dataset main line (pages 1-6) only. When the GS130WI pages (7-8) are verified,
  add an objective such as "Run VIO with an RDK Stereo Camera GS130WI and build a 3D map", and use the title rule in
  LP2_HYBRID_OUTLINE.md section 1. The mapping title requires the mapping gate.
- 2026-10-31: page 6 (tuning) added: +30 min, objective 6, description "profile and tune".
- minutes_to_complete: estimate (install about 60 min, data about 20 min, VIO about 20 min, profiling about 30 min,
  overview and reading). Re-measure when page 2 is run as written.
- skilllevels Advanced: installs kernel packages and profiles a workload; confirm with the Learning Path reviewers.
- VIMS 0.0.6 is a validation release. D-Robotics reply v2 (2026-11-04): pin 0.0.6, no release date, keep the trial
  limit note; drobotics_vio source isn't public, so don't label tros_vims_doc as source. Update if that changes.
-->
