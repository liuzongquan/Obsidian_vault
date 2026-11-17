---
title: "Stability-Compensated Threshold Calibration for Selection-Conditioned Risk Control in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21384"
tags: ["SC-LEC", "风险控制", "选择性预测"]
---

# Stability-Compensated Threshold Calibration for Selection-Conditioned Risk Control in Large Language Models

论文提出Stability-Compensated LEC，修正阈值选择不稳定，在CommonsenseQA等上提供有限样本SCER控制并提升保留率。

[阅读原文](https://arxiv.org/abs/2611.21384)

## 内容

arXiv:2611.21384v1 Announce Type: new
Abstract: Large language models often produce hallucinated answers, motivating selective prediction policies that abstain on uncertain queries. However, heuristic uncertainty thresholds alone do not provide statistical control of errors among accepted predictions. Linear Expectation Constraints (LEC) reduce selection-conditioned error rate (SCER) calibration to a nonpositive expected linear-loss constraint, but the associated loss is non-monotonic in the acceptance threshold. We construct an exact counterexample under i.i.d. sampling demonstrating that LEC's empirical threshold-selection rule can violate the population SCER target. To address this risk-transfer gap, we introduce Stability-Compensated Linear Expectation Control (SC-LEC), which uses the negative linear risk of a theoretical full-data reference to compensate for threshold-selection instability. For local expansion beyond a safe anchor, we derive two finite-sample certificates: a stability-based certificate exploiting rank crossings and a direct certificate using the structure of threshold expansion to reduce conservatism. With a valid population anchor margin, our certificate conditions ensure finite-sample marginal SCER control, and independent margin certification further provides a $1-\delta$ high-probability guarantee for this calibration-averaged control. Experiments on CommonsenseQA, ARC-Challenge, and TriviaQA show useful retention gains beyond the same certified anchor, while revealing conservative behavior in small-margin regimes.
