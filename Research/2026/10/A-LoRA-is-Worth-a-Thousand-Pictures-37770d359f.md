---
title: "A LoRA is Worth a Thousand Pictures"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2412.12048"
tags: ["LoRA权重", "风格分析", "图像检索"]
---

# A LoRA is Worth a Thousand Pictures

提出直接在LoRA权重空间分析图像风格，无需生成样本即可在未见LoRA的聚类与检索任务上优于基于图像的方法。

[阅读原文](https://arxiv.org/abs/2412.12048)

## 内容

arXiv:2412.12048v2 Announce Type: replace
Abstract: Low-Rank Adaptation (LoRA) has become a standard approach for parameter-efficient fine-tuning of image diffusion models, with over 200K models trained to replicate artistic styles and shared in online communities. One way to analyze styles of LoRA models is to generate image samples and apply image-based features like CLIP. However, this generation requires additional computation and prompt selection. In this work, we propose analyzing styles directly in the LoRA weight space, bypassing these limitations while achieving better performance even on unseen LoRAs. Since in-the-wild LoRAs lack ground truth model details, we design an experimental setup and show that LoRA weights alone serve as effective feature representations of adapted styles, robust to variations in fine-tuning seeds and image selection. We extensively evaluate using SD1.5 (the most popular base model within online communities) across data domains (fine-art paintings, architectural photos) and diverse prompt settings, with a small-scale SDXL experiment further verifying generalization. These evaluations confirm that our approach, under the selected aspects of variability, preserves fine-grained styles and outperforms image-based methods in clustering and retrieval of unseen LoRAs.
