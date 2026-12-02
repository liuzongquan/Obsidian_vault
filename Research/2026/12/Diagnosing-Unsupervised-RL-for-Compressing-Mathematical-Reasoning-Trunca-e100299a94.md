---
title: "Diagnosing Unsupervised RL for Compressing Mathematical Reasoning: Truncation Avoidance and Policy Collapse"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.16578"
tags: ["无监督RL", "截断避免", "策略崩溃"]
---

# Diagnosing Unsupervised RL for Compressing Mathematical Reasoning: Truncation Avoidance and Policy Collapse

研究固定响应预算下用无监督RL压缩数学推理，长度与熵惩罚可降低截断率但训练后段出现策略崩溃。

[阅读原文](https://arxiv.org/abs/2603.16578)

## 内容

arXiv:2603.16578v2 Announce Type: replace-cross
Abstract: Compressing mathematical reasoning within a fixed response budget is a practical but underexplored setting, where responses that reach the generation limit without an EOS token are incomplete. We study whether unsupervised reinforcement learning (RL) with intrinsic lengthand entropy-based rewards can improve this fixed-budget outcome. We operationalize compression through truncation avoidance: the EOS-verified truncation rate decreases while mathematical accuracy is maintained or improved. Across four Large Language Models (LLMs), a direct length penalty (LP) and a cumulative token-entropy penalty (Ent) can produce a transient compression regime before policy collapse. Across the evaluated models, higher baseline mathematical performance is generally associated with a longer regime and later collapse. We further cluster tokenentropy trajectories to construct a responselevel entropy space. The expansion rate of its explored region increases near policy collapse, with generally later and smaller increases for models with higher baseline mathematical performance.
