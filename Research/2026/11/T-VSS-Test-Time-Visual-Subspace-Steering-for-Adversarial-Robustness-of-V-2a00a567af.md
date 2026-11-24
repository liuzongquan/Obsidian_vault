---
title: "T-VSS: Test-Time Visual Subspace Steering for Adversarial Robustness of Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.23132"
tags: ["T-VSS", "对抗鲁棒性", "测试时适应"]
---

# T-VSS: Test-Time Visual Subspace Steering for Adversarial Robustness of Vision-Language Models

在视觉特征空间构建样本特定低秩子空间做测试时校正，提升CLIP类模型对抗鲁棒性。

[阅读原文](https://arxiv.org/abs/2606.23132)

## 内容

arXiv:2606.23132v3 Announce Type: replace
Abstract: Contrastive vision-language models (VLMs), exemplified by CLIP, enable strong zero-shot visual recognition but remain highly vulnerable to adversarial perturbations. Recent test-time adaptation methods improve robustness without retraining. Prompt-based methods adapt learnable text prompts, while input-space methods optimize pixels or padding at test time. These approaches can improve predictions, but they do so through an indirect and expensive optimization path. We propose \textbf{Test-time Visual Subspace Steering (T-VSS)}, a lightweight defense that performs test-time adaptation directly in the visual feature space. T-VSS first builds a sample-specific low-rank subspace from multi-view feature residuals anchored at the attacked image. It then learns a shared feature correction within this subspace using reliability-weighted entropy minimization. By constraining adaptation to a compact visual geometry, T-VSS steers attacked features toward more stable and discriminative predictions while avoiding noisy full-space updates. Experiments on fine-grained, ImageNet, and ImageNet-OOD benchmarks show that T-VSS improves adversarial robustness while maintaining competitive clean accuracy and better efficiency than prior test-time adaptation methods. Code is available at \href{https://github.com/jhyukjang/T-VSS}{here}.
