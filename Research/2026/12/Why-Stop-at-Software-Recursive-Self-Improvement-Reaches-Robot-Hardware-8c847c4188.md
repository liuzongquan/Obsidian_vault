---
title: "Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39816"
tags: ["HardwareRSI", "硬件自改进", "机器人"]
---

# Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware

提出可重设计自身硬件与传感器的智能体框架，36项任务完成33项，真机成功设计夹爪套。

[阅读原文](https://arxiv.org/abs/2611.39816)

## 内容

arXiv:2611.39816v1 Announce Type: cross
Abstract: Agentic robots can improve their control programs and manipulation skills through experience, yet the hardware through which they act and sense typically remains fixed. We introduce HardwareRSI, to our knowledge the first framework for recursive self-improvement (RSI) of robot hardware in which a closed-loop manipulation agent can redesign its own hardware, including its mechanisms and sensors. The agent identifies limitations of its current hardware from execution feedback and uses observations from each modified design to guide the next hardware change. We further develop HardwareRSI-Bench to evaluate RSI of robot hardware across eight classes of simulated manipulation tasks drawn from real jobs. Within a budget of 30 attempts per task, the agent completes 33 of 36 tasks. It completes 3 with its original hardware and 30 after redesign, with multiple hardware changes on 21 of those 30 tasks. To test whether one hardware design can serve a family of related tasks, we evaluate four families of three tasks each. In three of these families, the agent solves all three tasks with the same design. A single design also completes a four-stage assembly task spanning multiple classes. The agent keeps improving after its first success: more efficient designs and practice cut the control steps a task takes by a median of 22%. On a physical robot, the agent uses feedback from a failed box lift to design gripper sleeves and successfully lifts the box with them.
