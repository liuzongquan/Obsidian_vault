---
title: "SemPhys: Semantic-Physical Co-Learning for Humanoid Motion Generation via Differentiable World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24074"
tags: ["SemPhys", "人形机器人", "可微世界模型"]
---

# SemPhys: Semantic-Physical Co-Learning for Humanoid Motion Generation via Differentiable World Models

用可微世界模型对仿真执行结果回传语义反馈，训练人形全身动作生成。

[阅读原文](https://arxiv.org/abs/2611.24074)

## 内容

arXiv:2611.24074v1 Announce Type: cross
Abstract: In human-robot collaboration, natural language lets people direct a humanoid's whole-body movements without programming joint trajectories. A common approach generates a kinematic reference from an instruction and relies on a tracking controller to execute it. However, as the controller maintains balance under contact constraints, the executed motion can depart from the reference in ways that change the action it conveys. Our central insight is that semantic alignment must be evaluated directly on the complete motion the robot physically executes. Building on this insight, we introduce \textbf{SemPhys}, a framework that trains motion generators using semantic feedback from simulated executions. A differentiable world model and a fixed tracking controller predict a short segment of a recorded execution. SemPhys inserts this prediction at its original position, scores the complete trajectory against the instruction, and backpropagates through the predicted segment. A paired anchoring loss stabilizes adaptation by keeping each generated reference close to its counterpart from the initial generator. On BONES-SEED, SemPhys largely preserves instruction retrieval accuracy from reference to execution and achieves the highest retrieval accuracy on executed motions among the evaluated methods.
