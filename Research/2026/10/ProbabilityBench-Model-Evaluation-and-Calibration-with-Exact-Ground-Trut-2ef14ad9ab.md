---
title: "ProbabilityBench: Model Evaluation and Calibration with Exact Ground-Truth Uncertainty"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17016"
tags: ["ProbabilityBench", "不确定性校准", "精确真值"]
---

# ProbabilityBench: Model Evaluation and Calibration with Exact Ground-Truth Uncertainty

提出ProbabilityBench基准，在三个模拟文本域提供精确类别概率与贝叶斯误差，评估16个模型的不确定性。

[阅读原文](https://arxiv.org/abs/2610.17016)

## 内容

arXiv:2610.17016v1 Announce Type: cross
Abstract: Evaluating model uncertainty on real-world data is challenging because each instance provides only a single observed label, leaving true conditional class probabilities unknown. To address this, we introduce ProbabilityBench, a benchmark that provides exact, instance-level class probabilities across three simulated text-based domains: peer review, covert information transfer, and credit risk. By explicitly defining the full data-generating process for each environment, we analytically compute both exact class probabilities and Bayes error. Furthermore, we provide a theoretical guarantee that rendering these cases into natural-language memos strictly preserves their underlying generative probabilities. This exactness enables direct measurement of reported probability quality via KL divergence. Across 16 evaluated models, most models on the observed cost-quality Pareto frontiers are decision models, including Jev and Perplexity Decider. Finally, ProbabilityBench serves as a meta-evaluation framework, leveraging known ground-truth values to benchmark the accuracy of standard calibration metrics and Bayes-error estimators themselves.
