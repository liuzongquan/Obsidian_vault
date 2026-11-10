---
title: "When to Trust Adaptation: Contextual Fusion for Transferable Vision-Language Prompting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11824"
tags: ["CAF", "视觉语言提示", "跨域迁移"]
---

# When to Trust Adaptation: Contextual Fusion for Transferable Vision-Language Prompting

提出上下文自适应融合CAF，在源数据学习固定融合系数以仲裁提示分支预测。

[阅读原文](https://arxiv.org/abs/2611.11824)

## 内容

arXiv:2611.11824v1 Announce Type: new
Abstract: When a vision-language model encounters a new class or domain, how much should it trust its learned prompts? Because source adaptation can correct pretrained errors on some target images while disturbing valid predictions on others, we introduce Contextual Adaptive Fusion (CAF), which retains four prediction branches by pairing frozen and prompted visual and textual representations. To arbitrate when branches disagree on an image, CAF combines each branch's predictive confidence with how frequently the branches favor its proposed class across the unlabeled target collection, placing greater trust in predictions that are locally confident yet less dominated by collection-wide frequency bias. The fusion coefficients are learned once on source data and remain fixed at inference. Trained on ImageNet, CAF achieves 69.96% average accuracy across ten cross-dataset benchmarks (1.92 percentage points above ManiPT) and remains highly competitive across four ImageNet variants, setting a new best of 52.21% on ImageNet-S. In base-to-novel transfer across eleven datasets, CAF further reaches 79.77% novel-class accuracy and an 82.81% harmonic mean. Code is available at https://github.com/zhenyuanchenai/CAF.
