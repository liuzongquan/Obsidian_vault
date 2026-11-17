---
title: "Technical Report of Auriga's 1:10 Scale Autonomous Vehicle Robot"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18855"
tags: ["自动驾驶", "1:10小车", "ROS"]
---

# Technical Report of Auriga's 1:10 Scale Autonomous Vehicle Robot

介绍1:10比例自动驾驶小车平台，ESP32嵌入式层加Jetson Orin NX感知决策，集成ROS与Stanley、PID、纯跟踪控制。

[阅读原文](https://arxiv.org/abs/2611.18855)

## 内容

arXiv:2611.18855v1 Announce Type: cross
Abstract: This report presents the design and implementation of Auriga Robotics' 1:10 scale autonomous vehicle, developed at Shahid Beheshti University's Robotics and Intelligent Automation Laboratory. The platform integrates a custom mechanical chassis, a distributed embedded system based on ESP32 microcontrollers, and a Jetson Orin NX module for high-level perception and control. The embedded layer manages sensor interfacing, real-time data acquisition, and actuator control, while the Jetson handles environment perception through deep-learning--based lane, sign, and traffic light detection, as well as decision-making and trajectory control. System communication is achieved via structured UART links, ensuring synchronized operation between perception and control subsystems. The vehicle's software stack incorporates ROS, modular firmware design, and multiple control algorithms---Stanley, PID, and Pure Pursuit---to achieve stable autonomous navigation in structured driving scenarios. The overall system demonstrates robust performance and reliability in urban-like environments, serving as a modular research platform for future autonomous driving studies.
