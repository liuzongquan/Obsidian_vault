---
title: "CAMP: Selection-Free Test-Time Out-of-Distribution Detection with Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06022"
tags: ["CAMP", "OOD检测", "视觉语言模型"]
---

# CAMP: Selection-Free Test-Time Out-of-Distribution Detection with Vision-Language Models

提出免样本筛选的协方差调整均值差投影方法CAMP用于测试时OOD检测，ImageNet-1K基准FPR@95TPR为5.30%，优于最强对比方法9.98%。

[阅读原文](https://arxiv.org/abs/2612.06022)

## 内容

arXiv:2612.06022v1 Announce Type: new
Abstract: Out-of-distribution (OOD) detection, which identifies test samples outside the in-distribution (ID) classes, is essential for reliable open-world deployment. Pretrained vision-language models enable zero-shot OOD detection using ID class names, and test-time methods further adapt the detector using an unlabeled test stream. However, existing test-time methods typically update their memories or proxies using only high-confidence samples. This selection bias overrepresents easy samples and excludes ambiguous ones, potentially limiting detection performance. To address this issue, we propose covariance-adjusted mean-difference projection (CAMP). Our key observation is that OOD samples shift the stream mean away from the ID mean toward the OOD feature region. CAMP computes the stream mean with equal weights and estimates the ID mean with confidence weights, both from all recent samples. It then adjusts their difference with the ID covariance to suppress variation within the known classes. Finally, each sample is scored by its projection onto this adjusted direction. CAMP requires no additional training or sample selection. Under the ideal condition, its score can be interpreted as a least-squares linear approximation of the density ratio between the stream and ID distributions. Across benchmarks built on ImageNet-1K, CIFAR-10, and CIFAR-100, CAMP achieved the best average performance in six of seven settings against zero-shot and test-time methods. On the ImageNet-1K benchmark, its false positive rate at a 95% true positive rate was 5.30%, compared with 9.98% for the strongest competing method. Further analyses showed that using all samples, rather than only confidently classified ones, improves CAMP's detection performance.
