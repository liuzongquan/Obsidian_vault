---
title: "PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38696"
tags: ["PAWN", "无人机导航", "世界模型"]
---

# PAWN: Progress-Aware World Action Models for UAV Vision-and-Language Navigation

为无人机视觉语言导航提出进度感知世界动作模型，预测候选动作后的进度与视觉潜变量。

[阅读原文](https://arxiv.org/abs/2611.38696)

## 内容

arXiv:2611.38696v1 Announce Type: cross
Abstract: Unmanned Aerial Vehicle (UAV) Vision-and-Language Navigation (VLN) requires agents to autonomously complete navigation tasks in environments following natural language instructions. Existing methods generate action sequences directly from current observations and instructions, lacking modeling of action execution consequences --- before execution, the model can neither anticipate changes in visual state nor evaluate the impact of different candidate sequences on navigation progress, thereby limiting further improvements in navigation performance. To address this, we propose PAWN, a Progress-Aware World Action Model (WAM) for UAV Vision-and-Language Navigation. PAWN introduces a policy head and a world model head built on a shared vision-language backbone: the policy head generates multiple candidate action sequences, while the world model head conditions on each candidate to jointly predict future task progress and future visual latents after execution. At inference time, the candidate with the highest predicted progress is selected for execution, enabling the agent to make anticipatory decisions grounded in expected navigation outcomes before execution. Experiments on AirNav and IndoorUAV demonstrate that PAWN achieves state-of-the-art performance among all compared methods, with ablation studies further validating the independent contribution of each component. Real-world UAV experiments further demonstrate that PAWN can transfer from simulation to the real world without additional fine-tuning, validating its practical deployment feasibility.
