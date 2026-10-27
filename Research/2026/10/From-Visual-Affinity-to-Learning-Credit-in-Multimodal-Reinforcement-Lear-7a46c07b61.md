---
title: "From Visual Affinity to Learning Credit in Multimodal Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32324"
tags: ["OVC", "多模态强化学习", "视觉信用"]
---

# From Visual Affinity to Learning Credit in Multimodal Reinforcement Learning

论文提出 Outcome-Conditioned Visual Credit 插件框架，按结果校准视觉证据的 token 级信用分配，在 GSPO 基础上六基准平均提升 1.86-2.39 个百分点。

[阅读原文](https://arxiv.org/abs/2610.32324)

## 内容

arXiv:2610.32324v1 Announce Type: new
Abstract: Reinforcement learning with verifiable rewards (RLVR) improves multimodal reasoning, but uniformly assigning a single response-level advantage to all tokens overlooks the distinct roles of visual observations and subsequent reasoning. Visual affinity alone is insufficient: predictive states may align with both image and prompt-context representations, and upweighting valid visual observations can amplify their negative-advantage updates when later reasoning fails. To address this issue, we propose \textbf{Outcome-Conditioned Visual Credit (OVC)}, a plug-in framework that separates visual-association measurement from token-level credit assignment and is adaptable to policy-optimization methods with uniform response-level advantage allocation. Relative Visual Encoding constructs a context-relative visual coordinate by contrasting each predictive state's affinity to image and prompt-context representations. Outcome-conditioned Evidence Calibration combines this coordinate with uncertainty-scaled predictive features and calibrates their contributions to outcome-discriminative evidence through mean contrasts between positive- and negative-advantage responses, scaled by regularized within-side variation. Visual association thus informs credit through observed outcome differences rather than directly determining update priority. Normalized Credit Allocation conditions the calibrated evidence on the response's advantage sign to produce positive token weights with unit global mean. These detached weights preserve advantage signs while modulating individual token-gradient contributions. OVC reuses existing rollouts without auxiliary reward models, process annotations, or inference-time modules. Instantiated through GSPO-token, OVC retains sequence-level clipping and consistently improves six-benchmark mean accuracy over GSPO across three models, with gains of 1.86-2.39 percentage points.
