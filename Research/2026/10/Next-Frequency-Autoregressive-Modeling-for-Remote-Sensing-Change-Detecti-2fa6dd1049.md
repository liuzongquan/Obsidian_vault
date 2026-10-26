---
title: "Next-Frequency Autoregressive Modeling for Remote Sensing Change Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.25815"
tags: ["Freq-RemoteVAR", "变化检测", "频域自回归"]
---

# Next-Frequency Autoregressive Modeling for Remote Sensing Change Detection

把遥感变化检测重构为频域自回归生成，按频率从粗到细预测变化掩码并引入变化质量控制。

[阅读原文](https://arxiv.org/abs/2607.25815)

## 内容

arXiv:2607.25815v2 Announce Type: replace
Abstract: Remote sensing change detection identifies land-cover changes from bi-temporal images. Most existing methods follow a one-shot dense prediction paradigm, directly regressing a change mask from fused features, but overlook the intrinsic frequency characteristics of change patterns. We propose Freq-RemoteVAR, a frequency autoregressive framework that reformulates change detection as structured generation in the frequency domain. Instead of predicting the change mask in one step, we introduce next-frequency prediction, where change information is progressively generated from coarse to fine. We design a frequency-aware mask tokenization strategy that decomposes change supervision into multi-frequency token targets via Fourier transformation and quantization. Based on this representation, we develop a Frequency VAR Transformer, which performs causal autoregressive modeling over frequency tokens. Starting from learned mask queries, it progressively predicts frequency-level tokens conditioned on previously generated tokens and bi-temporal image features, capturing long-range dependencies across frequency scales. We further introduce Scale-Aligned RoPE Cross Attention (SRCA), which aligns frequency-domain mask queries with spatial-domain bi-temporal features under a unified coordinate system, enhancing spatial-frequency consistency. To mitigate unreliable signals, a Change-quality Control module adaptively modulates generation through dynamic normalization, attention biasing, and spatial offset adjustment, suppressing pseudo-change responses and improving robustness. Experiments on CDD, GZ-CD, and LEVIR-CD show that Freq-RemoteVAR consistently outperforms existing methods, especially in challenging scenarios with complex appearance variations and noisy disturbances.
