---
title: "SCR: Detecting Backdoor-Poisoned Samples through Clean-Reference Residuals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24558"
tags: ["SCR", "后门检测", "干净参考残差"]
---

# SCR: Detecting Backdoor-Poisoned Samples through Clean-Reference Residuals

提出语义反事实残差化SCR，用少量干净参考样本重建特征并检测后门中毒样本，三个数据集上TPR超过99.5%。

[阅读原文](https://arxiv.org/abs/2611.24558)

## 内容

arXiv:2611.24558v1 Announce Type: new
Abstract: Deep neural networks are vulnerable to backdoor attacks, in which adversaries manipulate model predictions by injecting poisoned samples into training data. Detecting these samples remains challenging because legitimate semantic variation can obscure poisoning-related signals in learned representations. Consequently, class-level statistics used by existing detectors may flag benign feature deviations while overlooking poisoned samples that blend into the class distribution. In this paper, we propose Semantic Counterfactual Residualization (SCR), which uses a small set of clean reference samples to account for benign variation through sample-specific feature reconstruction. SCR identifies poisoned samples by detecting coherent deviations from these clean baselines, without requiring prior knowledge of the attacks. We evaluate SCR through experiments covering twelve dirty-label and clean-label attacks across CIFAR-10, CIFAR-100, and Tiny ImageNet. With a small clean-reference set, SCR achieves attack-averaged true positive rates above 99.5\% and false positive rates below 2\% on each dataset, outperforming eight representative detection baselines in macro-TPR.
