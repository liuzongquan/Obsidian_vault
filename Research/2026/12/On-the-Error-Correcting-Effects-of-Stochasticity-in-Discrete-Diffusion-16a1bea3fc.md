---
title: "On the Error-Correcting Effects of Stochasticity in Discrete Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26582"
tags: ["离散扩散", "随机性", "DCRS"]
---

# On the Error-Correcting Effects of Stochasticity in Discrete Diffusion

系统研究离散扩散中转移随机性的校正效应，提出DCRS采样，图像任务采样步数最多减少10倍。

[阅读原文](https://arxiv.org/abs/2605.26582)

## 内容

arXiv:2605.26582v2 Announce Type: replace-cross
Abstract: Discrete diffusion models achieve strong performance in text and image generation, but their inference remains slow and must inherently balance sampling efficiency and sample quality. In this work, we present a systematic study of how the \emph{degree of stochasticity} in Markov transitions governs the sampling tradeoff. We show that highly deterministic transitions converge rapidly but suffer from error accumulation, while more stochastic transitions converge more slowly yet can achieve higher final sample quality. Using an information-theoretic analysis, we identify the underlying mechanism as an error-correcting effect induced by \emph{redundant transitions} that symmetrically exchange mass between states, and show that these transitions can provably contract sampling errors. To demonstrate the practical implications of our theoretical findings, we propose \emph{Discrete Churn and Restart Sampling} (DCRS), a sampling procedure that injects controlled stochasticity by alternating between forward and reverse diffusion processes. Experiments on synthetic datasets and large-scale benchmarks show that DCRS improves the speed-quality tradeoff in the low number of function evaluations regime. On image datasets, DCRS achieves up to a $10\times$ reduction in sampling steps compared to standard samplers while maintaining competitive sample quality, whereas on language benchmarks, we observe more nuanced behavior depending on the corruption process and sampling procedure.
