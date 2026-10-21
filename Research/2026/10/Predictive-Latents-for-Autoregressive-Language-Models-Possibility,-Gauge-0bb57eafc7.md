---
title: "Predictive Latents for Autoregressive Language Models: Possibility, Gauge, and Obstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28540"
tags: ["预测潜变量", "自回归模型", "风险分析"]
---

# Predictive Latents for Autoregressive Language Models: Possibility, Gauge, and Obstruction

理论分析自回归语言模型隐藏状态迭代的token风险、开环风险与可识别性障碍。

[阅读原文](https://arxiv.org/abs/2610.28540)

## 内容

arXiv:2610.28540v1 Announce Type: new
Abstract: Autoregressive language models are trained by next-token cross-entropy, yet several recent systems also iterate a hidden state without emitting a token: continuous thoughts, pause steps, and recurrent depth. This note separates three risks on one latent process. The token risk $R\_{\mathrm{tok}}$ scores a readout. The teacher-forced latent risk $R\_1$ scores a one-step map that sees the true hidden state. The open-loop risk $R\_H$ scores the same map after it has been iterated on its own outputs. If the Bayes next-token posterior is a function of a $k$-dimensional statistic with full-rank covariance, a width-$k$ latent, a linear least-squares transition, and a refit unembedding match the Bayes token predictor. The statistic is identified only up to an invertible gauge: whitening the residual stream does not change the token law once the unembedding is refit. The matching obstructions are sharp. A constant latent drives $R\_1$ to zero while token cross-entropy falls back to the marginal entropy. A perfect token predictor can still hide a null-space walk whose open-loop error grows linearly in the horizon. A small next-latent loss does not certificate next-token prediction, and a small next-token loss does not certificate free latent rollout, unless a rank or injectivity condition is stated with the number.
