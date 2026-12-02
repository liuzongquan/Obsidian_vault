---
title: "TARS: Transferable Assembly of Reusable Subtasks via Reinforcement Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01269"
tags: ["TARS", "子任务组装", "VLM推理"]
---

# TARS: Transferable Assembly of Reusable Subtasks via Reinforcement Learning

用强化学习让VLM动态组装可格式校验的子任务，结合复合奖励提升分割、计数与空间VQA的跨任务迁移。

[阅读原文](https://arxiv.org/abs/2612.01269)

## 内容

arXiv:2612.01269v1 Announce Type: cross
Abstract: We introduce TARS (Transferable Assembly of Reusable Subtasks), a reinforcement learning-based approach that enables Vision-Language Models (VLMs) to solve complex problems by dynamically assembling sequences of reusable, format-verifiable subtasks. To address the scarcity of supervisory signals for intermediate steps, which is the core challenge in compositional reasoning, TARS employs a composite reward function that couples final-answer accuracy with the structural adherence of intermediate subtask outputs. This design encourages the model to decompose complex problems into parsed, format-compliant segments, effectively turning reasoning into an automatically checkable process without requiring costly human-annotated traces or external semantic verifiers. We evaluate cross-task transfer performance across segmentation, counting, and spatial VQA benchmarks. Our results across multiple training seeds and two VLM backbones demonstrate that TARS achieves superior transfer proficiency compared to supervised fine-tuning and free-form reasoning RL. These findings suggest that learning to assemble typed, verifiable subtasks is an effective strategy for improving cross-task transfer in VLMs.
