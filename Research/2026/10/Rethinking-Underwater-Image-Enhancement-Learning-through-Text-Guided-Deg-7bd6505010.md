---
title: "Rethinking Underwater Image Enhancement: Learning through Text-Guided Degradation Curriculum"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29569"
tags: ["水下图像增强", "扩散模型", "课程学习"]
---

# Rethinking Underwater Image Enhancement: Learning through Text-Guided Degradation Curriculum

论文提出文本引导退化增强与渐进退化课程的水下图像增强框架，多个基准上性能优于既有方法。

[阅读原文](https://arxiv.org/abs/2610.29569)

## 内容

arXiv:2610.29569v2 Announce Type: replace
Abstract: Existing paired clean-degraded datasets have advanced learning-based underwater image enhancement, but they remain either limited in scale or difficult to acquire, and still fail to adequately cover the diverse degradations encountered in real-world underwater environments. Such scarce and insufficient data ultimately restrict the generalization of underwater image enhancement models, highlighting the need for realistic and controllable degradation modeling to better capture real underwater conditions and improve enhancement robustness. To this end, we propose a unified degradation-aware training framework for the underwater image enhancement task. A Text-Conditioned Degradation Augmentation Pipeline uses a text-guided diffusion model to synthesize diverse and semantically consistent degraded samples, providing paired data to support the subsequent curriculum learning strategy. The proposed Progressive Degradation Curriculum organizes training across multiple attributes and difficulty levels to promote balanced learning, and a Transmission-Guided One-Step Diffusion Model leverages this progressive process to better address the wide range of degradation severity and restoration ambiguity in underwater images. Extensive experiments on multiple underwater benchmarks demonstrate that our proposed method achieves superior performance. Our code and models will be released upon the publication of this work.
