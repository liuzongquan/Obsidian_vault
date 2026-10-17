---
title: "ChaosBench-Logic v2: Evaluating LLM Logical Reasoning over Dynamical Systems at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.24305"
tags: ["ChaosBench-Logic", "逻辑推理", "动力系统"]
---

# ChaosBench-Logic v2: Evaluating LLM Logical Reasoning over Dynamical Systems at Scale

发布含40886题的动力学系统逻辑推理基准，14个模型中区制转换推理仍接近随机（MCC 0.05）。

[阅读原文](https://arxiv.org/abs/2605.24305)

## 内容

arXiv:2605.24305v2 Announce Type: replace-cross
Abstract: Standard accuracy on binary reasoning benchmarks hides critical failure modes: prior collapse, inconsistency under paraphrase, and inability to reason about parameter-dependent dynamics. We present ChaosBench-Logic v2, a 40,886-question benchmark over 165 dynamical systems with 27 FOL predicates and 78 axiom edges, together with CARE (Calibration- and Adversarial-Robust Evaluation), a protocol that surfaces these pathologies. Evaluating 14 models, we find that regime-transition reasoning remains near random (MCC = 0.05) even for frontier models, whereas FOL deduction with given premises reaches MCC = 0.52. Per-family decomposition shows that the proprietary-model advantage concentrates on cross-indicator (+0.40) and consistency tasks, while open-source Qwen 2.5-32B dominates indicator diagnostics (0.91 vs. 0.45). Two models exhibit negative MCC on bifurcation questions, confirmed as systematic anti-correlation via confusion-matrix analysis.
