---
title: "Revisiting the Estimation of Unigram Surprisal in Computational Psycholinguistics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18414"
tags: ["单字Surprisal", "心理语言学", "蒙特卡洛"]
---

# Revisiting the Estimation of Unigram Surprisal in Computational Psycholinguistics

提出从同一语言模型估计单字surprisal的蒙特卡洛方法，统一框架后阅读时间预测贡献变化。

[阅读原文](https://arxiv.org/abs/2610.18414)

## 内容

arXiv:2610.18414v1 Announce Type: new
Abstract: Contextual and unigram surprisal are standard predictors of reading time in computational psycholinguistics. While contextual surprisal is typically derived from neural language models, unigram surprisal is usually obtained from independent corpus counts. Although both quantities are deterministic functionals of a single underlying distribution---capturing conditional and marginal structure respectively---this practice breaks their probabilistic link and may introduce estimation error from the mismatch. We propose three principles for estimating unigram surprisal in psycholinguistic research, including the requirement that both quantities be derived from the same language model. We operationalize this principle by introducing a Monte Carlo estimator of unigram surprisal from a language model, along with a marginalized variant that has lower variance empirically. When unigram surprisal is re-estimated under this unified framework, we find evidence that predictors change in their predictive contribution to reading time. We also confirm prior findings that frequency can be a stronger predictor of processing effort than contextual surprisal under this unified framework.
