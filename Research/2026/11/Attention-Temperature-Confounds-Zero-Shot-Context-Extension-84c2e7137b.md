---
title: "Attention Temperature Confounds Zero-Shot Context Extension"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31113"
tags: ["注意力温度", "上下文扩展", "校准"]
---

# Attention Temperature Confounds Zero-Shot Context Extension

指出零样本上下文扩展的对比结果受注意力温度失校准干扰，按模型与长度校准温度后块稀疏训练、注意力dropout与ALiBi的表面优势消失。

[阅读原文](https://arxiv.org/abs/2611.31113)

## 内容

arXiv:2611.31113v2 Announce Type: replace-cross
Abstract: A training-time attention change is usually judged for zero-shot context extension against a dense baseline beyond the training length at the default temperature, $\tau = 1$. The outcome depends on how miscalibrated the baseline is there: the share of perplexity it recovers when its logits are sharpened by one scalar. Under the standard recipe (fp32 master weights), an 8k-trained baseline is 8-15% miscalibrated at 30k in three seed-paired 365M twins; in one, this makes the block-sparse-trained twin look 7% better, which calibration removes. In pure-bf16 training without master weights the miscalibration is several times larger. An AdamW step ($\beta\_2 = 0.95$) on a normalisation gain initialised at 1.0 is below half the bf16 spacing at peak learning rates under $1.7\times10^{-3}$, so the gain never moves (22 checkpoints). The baseline is 37-58% miscalibrated, and block-sparse pretraining, attention dropout and ALiBi look 6-35% better. Calibrating one temperature per model and length removes all three advantages, leaves ALiBi 5% behind RoPE and keeps part of the gain of a positive control, NTK-aware scaling. Unfreezing the gains reverses the block-sparse advantage at 365M and removes 71-89% of it at 1.2B. We recommend reporting extension results at calibrated temperatures and checking that normalisation gains moved.
