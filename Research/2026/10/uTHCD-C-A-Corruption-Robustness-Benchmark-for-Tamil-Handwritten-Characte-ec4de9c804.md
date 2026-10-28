---
title: "uTHCD-C: A Corruption-Robustness Benchmark for Tamil Handwritten Character Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36850"
tags: ["uTHCD-C", "泰米尔文识别", "鲁棒性基准"]
---

# uTHCD-C: A Corruption-Robustness Benchmark for Tamil Handwritten Character Recognition

发布泰米尔手写字符识别多腐蚀鲁棒性基准uTHCD-C，比较九种架构并给出mCE基线。

[阅读原文](https://arxiv.org/abs/2610.36850)

## 内容

arXiv:2610.36850v1 Announce Type: new
Abstract: Evaluation of Tamil handwritten character recognition (HCR) has largely focused on clean test images, and a standardized multi-corruption robustness benchmark for isolated Tamil HCR has not been established. We introduce uTHCD-C, a corruption-robustness benchmark based on the unconstrained Tamil Handwritten Character Database (uTHCD). The benchmark defines ten corruption types, including a handwriting-specific stroke-thinning corruption, at five severity levels. We evaluate nine convolutional and transformer-based architectures using five-fold stratified cross-validation and writer-independent testing. Robustness is quantified using mean Corruption Error (mCE), normalized against a VGG16-BN reference. We additionally compare parameter count, computational complexity, and inference throughput to characterize the computational requirements of the evaluated architectures. The results establish comparative robustness baselines for Tamil HCR, revealing substantial differences across architectures: ConvNeXt and Swin achieve the lowest mCE values (0.75 and 0.83, respectively), whereas ShuffleNet and MnasNet exhibit higher values (1.55 and 1.85, respectively). The accompanying efficiency measurements characterize the trade-offs between corruption robustness and computational requirements. By providing standardized corruption configurations, evaluation protocols, and comparative results, uTHCD-C establishes a reproducible basis for future research on robust and computationally efficient Tamil HCR.
