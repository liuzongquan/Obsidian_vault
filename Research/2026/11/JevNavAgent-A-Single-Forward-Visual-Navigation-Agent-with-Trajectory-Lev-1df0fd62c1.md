---
title: "JevNavAgent: A Single-Forward Visual Navigation Agent with Trajectory-Level RL for Gigapixel Pathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28766"
tags: ["JevNavAgent", "病理WSI", "视觉导航Agent"]
---

# JevNavAgent: A Single-Forward Visual Navigation Agent with Trajectory-Level RL for Gigapixel Pathology

提出2B参数的JevNavAgent，单次前向预测决策分布并结合轨迹级GRPO，在WSI-VQA上比前沿VLM agent快约12倍。

[阅读原文](https://arxiv.org/abs/2611.28766)

## 内容

arXiv:2611.28766v1 Announce Type: new
Abstract: Gigapixel whole-slide images (WSIs) exceed single-pass vision-language model (VLM) capacity at cellular resolution, while multiple instance learning relies on query-agnostic offline patching without interactive reasoning. Multi-step VLM navigation agents inspect regions on demand, yet face two bottlenecks: (1) autoregressive action decoding incurs heavy latency, throttling exploration and online multi-trajectory RL; and (2) offline distillation suffers from an existential-versus-universal stopping asymmetry between positive detection and negative exclusion, inducing thumbnail and kinematic shortcuts while leaving policies prone to passing metastases without stopping. Under the Jev (System One) paradigm, a model predicts distributions over predefined decision spaces in one forward pass (0 generated tokens) while deterministic code executes navigation. We build JevNavAgent, a 2B-parameter agent combining factorized stopping, spatial-candidate, and contextual-bilinear answer heads with overview modality dropout. We pair Stage-1 offline counterfactual trajectory alignment (mitigating depth and panning shortcuts) with Stage-2 online trajectory-level GRPO (Traj-GRPO), using decoding-free rollouts to optimize branch-level lesion discovery, in-polygon stopping, and step-wise confidence gain. On Clean Visual WSI-VQA, JevNavAgent achieves 51.57% multi-scale (50.43% terminal-step) overall and 51.39% focal accuracy, outperforming frontier VLM agents and 4B-11B open-source cascades while running nearly 12x faster than frontier APIs (5.63s vs. 66.64-70.04s). On CAMELYON16 Official Test, Traj-GRPO reaches 22.45% localization (converting 11/12, or 91.7%, of visited tumors into grounded stops) with 93.75% specificity and 69.77% slide accuracy, surpassing Stage-1 SFT under matched stopping rules alongside zero-shot budget scaling.
