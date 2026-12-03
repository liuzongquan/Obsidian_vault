---
title: "Entropy Minimization without Model Collapse: Mitigating Prediction Bias in Medical Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02339"
tags: ["DSBR", "熵最小化", "测试时适应"]
---

# Entropy Minimization without Model Collapse: Mitigating Prediction Bias in Medical Imaging

指出熵最小化因预测偏置导致模型崩溃，提出DSBR目标均衡各类贡献，在四个医学影像数据集与ImageNet-C上稳定适应。

[阅读原文](https://arxiv.org/abs/2606.02339)

## 内容

arXiv:2606.02339v2 Announce Type: replace-cross
Abstract: Entropy minimization (EM) is the dominant objective for test-time adaptation, yet its failure mode, model collapse, remains poorly understood. In this work, we show that distribution shifts can cause feature clusters corresponding to distinct classes in the model's representation space to merge, while the decision boundary remains fixed. This induces a systematic skew in the predicted class distribution, referred to as prediction bias. Prediction bias refers to a shift in the predicted class distribution, with some classes overrepresented and others suppressed. We show that entropy minimization amplifies this prediction bias by tightening the existing clusters, reinforcing the incorrect groupings until all predictions collapse to a trivial solution. Next, to demonstrate the significance of prediction bias and mitigate it, we further propose Distribution Shift Bias Reduction (DSBR), a bias-correcting objective that specifically targets this failure mode by equalizing the contribution of each predicted class to the unsupervised entropy minimization loss. To study this failure mode, we design suitable adaptation settings using four medical-imaging datasets and additionally evaluate on ImageNet-C. We find that DSBR consistently stabilizes test-time adaptation, prevents model collapse, and matches or outperforms the state-of-the-art methods. Moreover, DSBR operates solely at test-time. Our code is available at https://entropy-minimization-dsbr.github.io/
