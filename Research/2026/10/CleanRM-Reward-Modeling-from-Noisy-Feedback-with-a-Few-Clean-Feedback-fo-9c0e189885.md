---
title: "CleanRM: Reward Modeling from Noisy Feedback with a Few Clean Feedback for RLHF"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21138"
tags: ["CleanRM", "噪声奖励", "RLHF"]
---

# CleanRM: Reward Modeling from Noisy Feedback with a Few Clean Feedback for RLHF

论文提出 CleanRM，用少量干净反馈经最优传输校准样本级噪声率，理论上对干净风险无偏并提升下游 RLHF 对齐。

[阅读原文](https://arxiv.org/abs/2610.21138)

## 内容

arXiv:2610.21138v1 Announce Type: new
Abstract: Feedback noise is pervasive in preference data, arising from subjective human judgments, annotation mistakes, and imperfect LLM judges. Standard reward modeling trained on such feedback yields a biased estimate of the clean risk. Although classical denoising methods are directly applicable to noisy feedback learning, they generally assume a uniform noise ratio across samples. However, this assumption fails for feedback data, where noise is intrinsically sample-wise. To address this challenge, we propose CleanRM, which uses a few clean feedback to calibrate sample-wise noise ratios via optimal transport. Specifically, CleanRM aligns the joint distribution of preferences reverted from noisy feedback with that of clean feedback and then trains the reward model using a noise-corrected surrogate loss. Theoretically, we prove that the resulting objective is unbiased with respect to the clean risk. Extensive experiments demonstrate that CleanRM outperforms state-of-the-art denoising baselines and yields more effective downstream RLHF alignment.
