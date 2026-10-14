---
title: "GeoMotionGPT: Geometry-Aligned Motion Understanding with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.07632"
tags: ["GeoMotionGPT", "几何对齐", "运动理解"]
---

# GeoMotionGPT: Geometry-Aligned Motion Understanding with Large Language Models

提出强制运动码本与LLM嵌入空间正交的几何对齐框架，HumanML3D平均指标提升22.4%。

[阅读原文](https://arxiv.org/abs/2601.07632)

## 内容

arXiv:2601.07632v5 Announce Type: replace-cross
Abstract: Discrete motion tokenization has recently enabled Large Language Models (LLMs) to serve as versatile backbones for motion understanding and motion-language reasoning. However, existing pipelines typically decouple motion quantization from semantic embedding learning, linking them solely via token IDs. This approach fails to effectively align the intrinsic geometry of the motion space with the embedding space, thereby hindering the LLM's capacity for nuanced motion reasoning. We argue that alignment is most effective when both modalities share a unified geometric basis. Therefore, instead of forcing the LLM to reconstruct the complex geometry among motion tokens from scratch, we present a novel framework that explicitly enforces orthogonality on both the motion codebook and the LLM embedding space, ensuring that their relational structures naturally mirror each other. Specifically, we employ a decoder-only quantizer with Gumbel-Softmax for differentiable training and balanced codebook usage. To bridge the modalities, we use a sparse projection that maps motion codes into the LLM embedding space while preserving orthogonality. Finally, a two-stage orthonormal regularization schedule enforces soft constraints during tokenizer training and LLM fine-tuning to maintain geometric alignment without hindering semantic adaptation. Extensive experiments show that our framework improves the aggregated Average by 22.4% over the strongest baseline on HumanML3D and by 14.4% on KIT-ML, while ablations confirm the effectiveness of the tokenizer, projection, and regularization designs.
