---
title: "Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35817"
tags: ["ZAP", "机器人策略", "仿真训练"]
---

# Pretraining Knows What, Simulation Teaches How: Compositional Generalization for Agentic Robotics

仅在仿真原始任务上自学运动技能，真机任务成功率96.7%，与GPT-6 Astra持平且快3倍、便宜17倍。

[阅读原文](https://arxiv.org/abs/2610.35817)

## 内容

arXiv:2610.35817v3 Announce Type: replace-cross
Abstract: Frontier models such as GPT-6 Astra now directly control robots and can generalize better than vision-language-action models (VLAs). We argue that this ability could arise from two distinct, composable skills: semantic reasoning, to understand what a task asks for in a scene, and motion control, to move the robot to do it. We show that small open VLMs are already capable of the first and mainly lack the second. We introduce Zero-real Agent Policy (ZAP), a recipe that teaches this missing motion skill, entirely in simulation on simple primitive tasks and from the model's own successes, with no frontier teacher or distillation and no real-world robot data. ZAP reaches 96.7% success on real-world tasks, matching GPT-6 Astra in our harness while running 3x faster and 17x cheaper, and 74.0% on a bimanual adaptation of RoboLab-120, on par with GPT-6 Astra's 72.2%. ZAP also generalizes to new objects, goals, and strategies, and in simulation to a robot embodiment on which it never trained.
