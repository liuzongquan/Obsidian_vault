---
title: "Japanese Handwriting Generation Based on Human Preference Feedback Using Direct Preference Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14743"
tags: ["DPO", "日文手写", "偏好优化"]
---

# Japanese Handwriting Generation Based on Human Preference Feedback Using Direct Preference Optimization

论文用直接偏好优化结合人类偏好反馈改进日文手写生成的结构准确度。

[阅读原文](https://arxiv.org/abs/2610.14743)

## 内容

arXiv:2610.14743v1 Announce Type: new
Abstract: We propose a Japanese handwriting generation framework that integrates human preference feedback using Direct Preference Optimization (DPO) to align generative models with human cognitive and stylistic preferences. While font generation technologies leveraging Generative Adversarial Networks and diffusion models have advanced significantly, applying these approaches to handwriting generation presents unique challenges. Font generation is a deterministic process yielding consistent styles. Handwriting generation, on the other hand, is inherently non-deterministic. In handwriting, glyph shapes never match exactly even when the same writer writes the same character. We define this shape difference as handwriting variability. Although this variability is essential for conveying the natural quality of human writing, it complicates model training and substantially increases data collection costs to capture diverse distribution patterns. To address these limitations, we incorporate human perceptual feedback into the training loop of handwriting generation. While collecting extensive handwritten data is costly, evaluating pairwise preferences between two generated samples remains very easy for humans. Applying DPO, an efficient RL-free preference optimization method, to our generation model enables high-quality handwriting generation without relying on large-scale dataset collection. Experimental results across four distinct Japanese handwriting styles demonstrate that DPO-based training enhances overall structural accuracy. However, in highly complex styles with significant variability, such as brush pen writing, the model fails to capture style-specific features. These findings highlight a critical challenge in extending DPO to complex handwriting styles.
