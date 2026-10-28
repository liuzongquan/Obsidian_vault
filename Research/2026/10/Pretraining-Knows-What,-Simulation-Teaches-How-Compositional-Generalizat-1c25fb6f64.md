---
title: "Pretraining Knows What, Simulation Teaches How: Compositional Generalization in a Sim-Trained Robot Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35817"
tags: ["ZAP", "仿真训练", "GRPO"]
---

# Pretraining Knows What, Simulation Teaches How: Compositional Generalization in a Sim-Trained Robot Agent

ZAP仅用仿真微调27B模型驱动机器人，真实任务成功率96.7%，超越MolmoAct2且成本更低。

[阅读原文](https://arxiv.org/abs/2610.35817)

## 内容

arXiv:2610.35817v2 Announce Type: replace-cross
Abstract: A robot policy needs to understand what a task is asking for in a scene, and how to move the robot to accomplish that task. To achieve these two skills, we introduce Zero-real Agent Policy (ZAP), a recipe that teaches a small off-the-shelf vision-language model to control a robot via a simple tool harness. We use a pretrained 27B parameter model to bootstrap world understanding and reasoning, followed by supervised fine-tuning and GRPO on simple simulated tasks to teach it how to move the robot. Without observing real-world robot data during training, ZAP reaches 96.7% success on real-world tasks, matching GPT-6 Astra in our harness and outperforming the MolmoAct2 VLA (33.3%), while running 3x faster and 17x cheaper than GPT-6 Astra. Furthermore, ZAP also generalizes to an unseen embodiment as well as new objects, goals and strategies never seen during training. On a single-arm Franka, ZAP reaches 55.9% on RoboLab-120, 4.9 percentage points ahead of the leading VLA/WAM baseline.
