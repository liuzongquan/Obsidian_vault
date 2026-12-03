---
title: "AnchorVLA: Bridging Discrete Decisions and Continuous Trajectories for Vision-Language-Action Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.03182"
tags: ["AnchorVLA", "VLA规划", "Bench2Drive"]
---

# AnchorVLA: Bridging Discrete Decisions and Continuous Trajectories for Vision-Language-Action Planning

提出AnchorVLA以行为级轨迹锚点衔接高层推理与连续轨迹生成，Bench2Drive成功率77.28。

[阅读原文](https://arxiv.org/abs/2607.03182)

## 内容

arXiv:2607.03182v2 Announce Type: replace-cross
Abstract: Vision-Language-Action (VLA) models have been introduced into driving planning to improve long-tail generalization, commonsense reasoning, high-level semantic understanding, and explainability. However, existing VLA planners mainly follow planning-head-based trajectory prediction or full-trajectory autoregressive generation: the former only weakly constrains continuous trajectory generation with VLA reasoning, while the latter requires long sequences of low-information-density coordinate tokens, resulting in inefficient inference. To address these limitations, we propose \textbf{AnchorVLA}, a hierarchical decision-anchored VLA planning framework that uses trajectory-pattern anchors as an explicit interface between high-level VLA reasoning and continuous trajectory execution. Specifically, \textbf{Decision-as-Anchor Representation} (DAAR) represents behavior-level driving decisions with anchor tokens, each encoding an entire local motion pattern rather than a single coordinate point. \textbf{Decision-Anchored Residual Flow} (DARF) then generates fine-grained continuous trajectories in the selected anchor-defined residual space, capturing multi-modal execution refinements after high-level decision making. By reasoning over compact behavior-level trajectory-pattern anchors instead of autoregressively generating waypoint sequences, AnchorVLA preserves LLM-based decision making while improving inference efficiency, establishing an explicit behavior-level interface between language reasoning and continuous action generation. Experiments on the Bench2Drive closed-loop benchmark show that AnchorVLA achieves a state-of-the-art Success Rate of 77.28 and a competitive Driving Score of 89.92.
