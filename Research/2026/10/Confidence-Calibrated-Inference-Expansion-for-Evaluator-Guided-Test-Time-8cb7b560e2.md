---
title: "Confidence-Calibrated Inference Expansion for Evaluator-Guided Test-Time Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20836"
tags: ["置信度校准", "测试时推理", "算力分配"]
---

# Confidence-Calibrated Inference Expansion for Evaluator-Guided Test-Time Reasoning

论文将评测器引导推理建模为三动作控制器，校准动作置信度后在线算力降低约 30% 与 16%。

[阅读原文](https://arxiv.org/abs/2610.20836)

## 内容

arXiv:2610.20836v1 Announce Type: new
Abstract: Evaluator-guided reasoning presents a local control problem at every step: trust the current answer, return a fallback, or spend more inference. We formulate this choice as a compute-aware three-action controller, scoring terminal actions by predicted answer success and expansion by a rollout-based continuation-success surrogate, with compute cost priced explicitly. A local action-gap analysis characterizes when score errors can change a decision, while an expected regret bound accounts for errors along the realized expansion path. Guided by this analysis, we learn and calibrate action-specific confidence estimates, with local uncertainty penalties for ambiguous decisions. On held-out width expansion and revision tasks, the controller improves observed utility over calibration-selected fixed policies while reducing normalized online compute by about 30% and 16%, respectively. Across four Qwen3-8B seeds, compute is lower than fitted Q in both settings, while utility differences are small and mixed. The results frame evaluator-guided reasoning as resource allocation under uncertainty, rather than a uniformly stronger reasoner.
