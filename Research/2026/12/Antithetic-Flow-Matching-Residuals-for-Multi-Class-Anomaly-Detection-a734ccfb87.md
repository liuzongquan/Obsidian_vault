---
title: "Antithetic Flow-Matching Residuals for Multi-Class Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01546"
tags: ["AFR", "异常检测", "流匹配"]
---

# Antithetic Flow-Matching Residuals for Multi-Class Anomaly Detection

提出AFR方法，用对偶噪声对的流匹配一步x预测残差做多类异常检测，在MVTec AD等基准单模型无类别标签下取得SOTA。

[阅读原文](https://arxiv.org/abs/2612.01546)

## 内容

arXiv:2612.01546v1 Announce Type: new
Abstract: A generative model of normal images can find defects by restoring a noised test image and comparing it with the input. The accuracy of this approach heavily depends on two characteristics of the noise, its amount and its randomness. An optimum level is dependent on the defect. Moreover, an arbitrary choice of sampled noise introduces an error of its own. We present AFR (antithetic flow-matching residuals), which detects anomalies by observing the one-step x-predictions of a flow-matching diffusion transformer (DiT) trained on frozen DINOv2 features. At every noise level along the straight path between Gaussian noise and data, AFR averages the predictions of only one antithetic noise pair, $\epsilon$ and $-\epsilon$, as opposed to multiple random noise draws. This cancels the part of the prediction error that changes sign with the noise sample while costing only two independent samples. AFR then averages the residual over 10 noise levels and measures each feature channel in units of its normal error. This is done so that defects in precisely predicted channels are not drowned by the others. With one model per dataset and no category labels, AFR outperforms recent state-of-the-art multi-class anomaly detection methods on MVTec AD, VisA and BTAD, at 36 ms per image including the encoder. Code and models are available at https://github.com/Vshayan/Antithetic-Flow-Matching.
