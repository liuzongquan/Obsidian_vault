---
title: "Can We Use Saliency Maps for the Evaluation of Generative Image Models?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23411"
tags: ["显著图", "生成图像评测", "伪影分析"]
---

# Can We Use Saliency Maps for the Evaluation of Generative Image Models?

训练生成器专属真伪分类器并用显著图分析其判据，提出结合精度与归因的复合评分以对齐人类判断。

[阅读原文](https://arxiv.org/abs/2610.23411)

## 内容

arXiv:2610.23411v1 Announce Type: new
Abstract: Evaluating generative image models remains challenging, as commonly used metrics depend on fixed pretrained feature extractors optimized for different tasks that do not always align with human realism perception across datasets and model families. To address this limitation, we investigate a human-inspired evaluation framework that avoids representations learned for unrelated tasks. Specifically, we train a generator-specific classifier to distinguish real images from samples produced by a given model and analyze its decisions using saliency maps. Across diverse benchmarks, we observe that these classifiers learn generator-specific artifacts rather than a universal notion of "fakeness", exhibiting strong accuracy and limited cross-generator transfer. This makes saliency analysis particularly informative: the resulting attribution maps highlight visual cues and structural irregularities characteristic of each model's outputs. By combining classification accuracy and saliency information, we obtain a composite score aligned with human judgments, without relying on large pretrained backbones and using only real and generated samples from the evaluated model.
