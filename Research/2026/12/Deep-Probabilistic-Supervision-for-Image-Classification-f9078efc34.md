---
title: "Deep Probabilistic Supervision for Image Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.24162"
tags: ["DPS", "概率监督", "校准"]
---

# Deep Probabilistic Supervision for Image Classification

提出深度概率监督，用近似贝叶斯推断构造样本级目标分布，提升测试精度并显著降低ECE，标签噪声下更鲁棒。

[阅读原文](https://arxiv.org/abs/2512.24162)

## 内容

arXiv:2512.24162v3 Announce Type: replace
Abstract: Supervised training of deep neural networks for classification typically relies on hard targets, which promote overconfidence and can limit calibration, generalization, and robustness. Self-distillation methods aim to mitigate this by leveraging inter-class and sample-specific information present in the model's own predictions, but often remain dependent on hard targets without explicitly modeling predictive uncertainty. With this in mind, we propose Deep Probabilistic Supervision (DPS), a principled learning framework that constructs sample-specific target distributions via approximate Bayesian inference on the model's own predictions and remains independent of hard targets after initialization. We show that DPS generally yields higher test accuracy (e.g., +1.7 percentage points for DenseNet-201 on TinyImageNet) and significantly lower Expected Calibration Error (ECE) (-72% for ResNet-50 on CIFAR-100) than existing self-distillation methods. When combined with a contrastive loss, DPS achieves state-of-the-art robustness under label noise. The source code is available at https://github.com/antonadelow/DPS.
