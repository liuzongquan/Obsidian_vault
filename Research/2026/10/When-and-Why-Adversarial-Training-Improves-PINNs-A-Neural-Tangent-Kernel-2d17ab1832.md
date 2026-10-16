---
title: "When and Why Adversarial Training Improves PINNs: A Neural Tangent Kernel Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.15959"
tags: ["PINNs", "对抗训练", "神经切线核"]
---

# When and Why Adversarial Training Improves PINNs: A Neural Tangent Kernel Perspective

基于GAN判别器提出分析框架，从神经切线核视角解释对抗训练为何及何时改善物理信息神经网络。

[阅读原文](https://arxiv.org/abs/2605.15959)

## 内容

arXiv:2605.15959v2 Announce Type: replace-cross
Abstract: Physics-informed neural networks (PINNs) are powerful surrogates for differential equations but are notoriously difficult to train due to spectral bias, stiffness, and poor accuracy on high-frequency or multiscale solutions. Adversarial training based on generative adversarial networks (GANs) has recently gained surprisingly strong empirical results in improving training, but the underlying mechanisms remain elusive. To this end, we propose a new analysis framework for adversarially trained PINNs, based on the key observation of how the discriminator in GANs can influence the training dynamics of PINNs. The framework first provides a much needed theoretical grounding to why and when adversarial training is effective in PINNs, then presents a unified analysis of GANs variants in such training, and finally leads to a new, practical, efficient training algorithm for PINNs. Empirical results demonstrate that our method can significantly reduce the pathology of PINNs training, thereby providing better models with superior performances, often several magnitudes more accurate than alternative methods.
