---
title: "Dual Deconvolution Filtering-aided Waveform Segmentation for Quantitative Fault Diagnosis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 64
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03128"
tags: ["轴承故障诊断", "D2FWS", "可解释"]
---

# Dual Deconvolution Filtering-aided Waveform Segmentation for Quantitative Fault Diagnosis

提出D2FWS双反卷积滤波与波形分割方法，用声发射信号实现可解释的轴承定量故障诊断。

[阅读原文](https://arxiv.org/abs/2612.03128)

## 内容

arXiv:2612.03128v1 Announce Type: new
Abstract: Accurate quantitative fault diagnosis of rolling bearings remains challenging due to the discrete nature of conventional data-driven models, which are unable to capture the continuous evolution of damage and often lack interpretability. To overcome these limitations, this paper proposes an interpretable quantitative fault diagnosis method based on a time-frequency Dual Deconvolution Filtering-aided Waveform Segmentation (D2FWS) using acoustic emission (AE) signals. Inspired by the sensitivity of the Gini index to cyclostationary fault impulses in rotating machinery, a differentiable SoftRank Gini index is theoretically developed to enhance model compatibility and interpretability. Two interpretable modules, including a time-domain deconvolution module maximizing the SoftRank Gini index and a frequency-domain deconvolution module maximizing the envelope spectrum SoftRank Gini index, are designed to achieve adaptive filtering and feature enhancement. Their complementary representations are fused through a dual-branch X-shaped segmentation network, trained under a hybrid constraint combining class-weighted Lovasz-Softmax loss and unsupervised dual-branch consistency difference loss. By extracting and measuring double-impulse intervals, the proposed method constructs a fault fingerprint map that quantitatively reveals the bearing degradation process. Experimental results on both simulated and natural degradation experimental datasets verify the proposed method's superior performance in terms of accuracy, robustness, and interpretability for continuous bearing health monitoring.
