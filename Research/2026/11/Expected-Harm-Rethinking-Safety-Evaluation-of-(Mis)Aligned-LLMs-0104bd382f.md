---
title: "Expected Harm: Rethinking Safety Evaluation of (Mis)Aligned LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.01600"
tags: ["Expected Harm", "执行可能性", "越狱评估"]
---

# Expected Harm: Rethinking Safety Evaluation of (Mis)Aligned LLMs

提出按执行可能性加权的期望危害指标，发现模型存在反向风险校准，并可将现有越狱攻击成功率最高提升2倍。

[阅读原文](https://arxiv.org/abs/2602.01600)

## 内容

arXiv:2602.01600v2 Announce Type: replace-cross
Abstract: Current evaluations of LLM safety predominantly rely on severity-based taxonomies to assess the harmfulness of models' responses to malicious queries. We argue that this formulation requires re-examination as it implicitly equates model output with realized harm while neglecting Execution Likelihood-the conditional probability of a threat being realized by a real-world actor given a model's response. In this work, we introduce Expected Harm, a metric that weights the severity of a jailbreak by its execution likelihood, modeled as a function of execution cost. Through empirical analysis of state-of-the-art models, we reveal a systematic Inverse Risk Calibration: models disproportionately exhibit stronger refusal behaviors for low-likelihood (high-cost) threats while remaining vulnerable to high-likelihood (low-cost) queries. Mechanistically, we first provide an analysis using linear probing, revealing that while refusal mechanisms linearly separate queries by severity, they do not use execution likelihood as an indicator for refusal. Then, we use Olmo-3's open-source staged checkpoints to trace the root cause of miscalibration to the Supervised Fine Tuning (SFT) training data distribution (82.8% of safety examples at cost levels 0-1) and show that cost representations are weak from the SFT stage onward. Finally, we demonstrate that this miscalibration creates a vulnerability: by exploiting this property, we increase the attack success rate of existing jailbreaks by up to $2\times$.
