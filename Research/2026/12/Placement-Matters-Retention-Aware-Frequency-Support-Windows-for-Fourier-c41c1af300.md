---
title: "Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05180"
tags: ["FourierFT", "频域PEFT", "保留感知"]
---

# Placement Matters: Retention-Aware Frequency-Support Windows for Fourier-Domain Parameter-Efficient Fine-Tuning

研究FourierFT可学习频点位置对预训练行为保留的影响，非零中心窗口降低退化12-15%。

[阅读原文](https://arxiv.org/abs/2612.05180)

## 内容

arXiv:2612.05180v1 Announce Type: new
Abstract: Parameter-efficient fine-tuning adapts a pretrained model to a new task while keeping its weights frozen, but the adapted model can still lose behavior it had on its pretraining distribution. Fourier-domain adapters such as FourierFT learn a small set of discrete Fourier transform (DFT) coefficients and reconstruct the weight update with an inverse 2-D DFT. They usually choose the learnable frequency locations uniformly at random over the whole frequency grid, or bias them using downstream accuracy alone. We ask a narrower question: at a fixed coefficient budget, does where the learnable coefficients are allowed to live affect how much pretrained behavior is degraded? We restrict the learnable coefficients to a frequency-support window, defined as a Cartesian product of circularly wrapped intervals around a configurable center frequency, and sample a fixed number of coordinates from it with a stored per-layer seed. On RoBERTa-base adapted to SST-2 (294,912 adapter parameters, five paired seeds), each of four windows centered away from zero frequency lowered the increase in pseudo-negative-log-likelihood on a fixed WikiText-2 probe by 12.4-14.7% relative to the zero-centered window. All five seeds favored the shifted window in every comparison (paired t = 4.07-11.03, df = 4; each comparison statistically significant). SST-2 accuracy stayed between 93.26% and 93.90%. The effect was a step-down followed by a plateau rather than a monotonic trend, and a RoBERTa-large run showed no statistically significant placement effect under the tested settings. We also describe a retention-aware procedure for selecting a placement, an optional load-time check that can reject adapters whose stored frequency coordinates do not match, and extensions that move the window during training.
