---
title: "Visual Foresight for Agentic Reasoning Before Action in Urban Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04916"
tags: ["PreAct-Nav", "视觉预见", "城市导航"]
---

# Visual Foresight for Agentic Reasoning Before Action in Urban Navigation

提出免训练导航框架，用动作条件世界模型预测未来视图辅助VLM推理后再行动。

[阅读原文](https://arxiv.org/abs/2610.04916)

## 内容

arXiv:2610.04916v2 Announce Type: replace-cross
Abstract: Urban navigation requires embodied agents to pursue long-horizon goals through local decisions based on egocentric observations. However, existing agentic navigation methods often struggle to translate distant goals into coherent local decisions. Their reliance on linguistic reasoning over transient observations or limited history constrains anticipation of action consequences, despite the importance of such foresight for navigating long and complex urban routes. To bridge this gap, we propose PreAct-Nav, a training-free agentic navigation framework that equips frozen policies with visual foresight for reasoning before action. Our central idea is to use predicted future views to assess proposed actions in the context of persistent medium-horizon subgoals and observed experience. At its core, a navigation memory module maintains the active subgoal and relevant experience across decisions, translating distant goals into actionable intermediate objectives. To enable visual foresight, a predictive world sandbox uses an action-conditioned world model (AC-WM) to generate future views of proposed movements, providing visual cues for reasoning about their consequences beyond the current observation. A vision-language model (VLM) reasoner interprets these predictions using the subgoal and accumulated experience to retain or revise actions. After execution, real observations are used to assess outcomes, correct inconsistent assumptions, and update memory to continue or reformulate the subgoal. Extensive evaluations demonstrate that the proposed PreAct-Nav improves action selection through memory updates and visual prediction, with more pronounced gains on longer routes and routes with more turns.
