---
title: "Entropy-Guided k-Guard Sampling for Long-Horizon Autoregressive Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.19488"
tags: ["ENkG", "视频生成", "采样策略"]
---

# Entropy-Guided k-Guard Sampling for Long-Horizon Autoregressive Video Generation

提出ENkG采样，按预测熵自适应调整核候选并保留最小top-k，在多个视频生成基准降低FVD/FID。

[阅读原文](https://arxiv.org/abs/2601.19488)

## 内容

arXiv:2601.19488v3 Announce Type: replace
Abstract: Autoregressive video models generate long sequences by repeatedly conditioning on their own predictions, so token-selection errors can affect subsequent frames. Fixed top-$k$ limits candidate count, while fixed top-$p$ adapts candidate count to each distribution but retains a prescribed probability mass. As predictive uncertainty varies across video tokens, adapting this retained mass provides a way to adjust sampling throughout generation. To address this, we propose Entropy-Guided $k$-Guard (ENkG) sampling, which combines CDF-calibrated adaptive nucleus selection and a minimum candidate guard in a single sampling rule. ENkG maps each token's predictive entropy to its percentile in a reference cumulative distribution function (CDF), estimated from separate calibration videos and frozen before generation. This percentile determines the nucleus threshold, while a small top-$k$ guard retains a minimum candidate set. The rule avoids manually specified entropy bounds; its settings are the probability range and guard size. ENkG requires no generator retraining or architectural change. Across DrivingWorld, VaVIM, and Cosmos on DiverseDrive, ENkG reduces FVD and FID by an average of 23.7% and 37.3% relative to their native samplers. In an additional controlled 200-frame evaluation of public DrivingWorld on 21 nuPlan recordings, ENkG obtains the lowest full-horizon FVD among eight fixed and adaptive sampling baselines, achieving an FVD of 780.23.
