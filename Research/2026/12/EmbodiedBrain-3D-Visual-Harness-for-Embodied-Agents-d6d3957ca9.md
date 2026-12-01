---
title: "EmbodiedBrain: 3D Visual Harness for Embodied Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39655"
tags: ["EmbodiedBrain", "具身智能体", "3D视觉"]
---

# EmbodiedBrain: 3D Visual Harness for Embodied Agents

提出面向具身Agent的3D视觉框架，含记忆库与联合动作空间，在Unitree G1上完成长程任务。

[阅读原文](https://arxiv.org/abs/2611.39655)

## 内容

arXiv:2611.39655v1 Announce Type: cross
Abstract: What do embodied agents call for in a 3D visual harness? To unleash the capabilities of existing vision--language models (VLMs) for embodied decision-making, we present EmbodiedBrain, a 3D visual harness that combines a model-managed memory bank, a flexible joint action space and pluggable task interfaces. The memory bank retains task-relevant information, including progress records, object locations, visual evidence and scene knowledge, while stored locations are visualized on bird's-eye views (BEV) alongside scene geometry and interaction history. Through joint action space, the model actively manages the memory bank and selects navigation targets by pointing in overhead view or BEV. Moreover, pluggable task interfaces then translate model actions into task-specific operations, adapting EmbodiedBrain to multiple embodied tasks. Experiments across vision-and-language navigation, object-goal navigation, lifelong tasks, embodied question answering and interaction tasks show competitive results without task-specific policy fine-tuning. Deployment on a Unitree G1 further validates EmbodiedBrain's effectiveness on a real-world long-horizon task requiring planning and memory. Further analyses offer insights into the design principles underlying its effectiveness. Code will be released.
