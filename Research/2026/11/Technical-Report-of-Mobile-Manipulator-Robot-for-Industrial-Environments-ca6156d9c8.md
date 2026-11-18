---
title: "Technical Report of Mobile Manipulator Robot for Industrial Environments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22852"
tags: ["@Work机器人", "移动操作", "Jetson"]
---

# Technical Report of Mobile Manipulator Robot for Industrial Environments

论文介绍Auriga Robotics的@Work移动操作机器人，采用麦克纳姆轮、五自由度机械臂、ESP32与Jetson Orin NX，集成SLAM与YOLO。

[阅读原文](https://arxiv.org/abs/2611.22852)

## 内容

arXiv:2611.22852v1 Announce Type: cross
Abstract: This paper presents the design and implementation of Auriga Robotics' mobile manipulator robot, developed at the Robotics and Intelligent Automation Laboratory, Department of Electrical Engineering, Shahid Beheshti University. Hereafter, this platform is referred to as the @Work Robot. The robot targets industrial tasks, with an emphasis on improving efficiency in repetitive or hazardous work environments. It uses a 4-wheel Mecanum drive for omnidirectional movement and a 5-degree-of-freedom manipulator arm with a 3D-printed gripper for object handling and navigation. The electronics consist of custom PCB boards built around ESP32 microcontrollers, together with an NVIDIA Jetson Orin NX that handles high-level processing and real-time system control. On the software side, Hector SLAM provides mapping and localization, A\* handles path planning, and YOLO performs real-time object detection. These modules draw on fused sensor data to deliver robust navigation and reliable collision avoidance. Overall, the system shows effective hardware-software integration, with consistent performance in autonomous navigation, object handling, and task execution in industrial-like settings.
