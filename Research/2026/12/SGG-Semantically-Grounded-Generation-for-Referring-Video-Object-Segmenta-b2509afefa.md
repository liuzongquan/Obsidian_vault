---
title: "SGG: Semantically Grounded Generation for Referring Video Object Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40670"
tags: ["SGG", "指代视频分割", "SAM2"]
---

# SGG: Semantically Grounded Generation for Referring Video Object Segmentation

提出SGG，用语义增强生成与SAM2视觉精炼解码改进指代视频目标分割。

[阅读原文](https://arxiv.org/abs/2611.40670)

## 内容

arXiv:2611.40670v1 Announce Type: new
Abstract: Referring video object segmentation (RVOS) aims to identify and segment target objects throughout a video according to a natural-language expression. Pretrained video generative models offer rich visual-linguistic correspondences and spatiotemporal representations for RVOS. However, adapting these models poses two key challenges: distinguishing language-specified targets within reconstruction-oriented video latents and recovering accurate and complete object masks from spatially imperfect generated representations. To address these challenges, we propose Semantically Grounded Generation (SGG), a generative RVOS framework that leverages semantic representations to unify language-conditioned target generation and visually grounded mask refinement. Specifically, we introduce Semantically Enhanced Generation (SEG), which couples a trainable semantic expert operating on frozen DINOv3 features with the mask-generating expert via gated spatiotemporal attention. Together with text modulation and text cross-attention, SEG enables semantically grounded video-to-mask generation. Visually Refined Decoding then reformulates latent decoding as prompt-conditioned segmentation using SAM2. Latent-derived spatial features guide the aggregation of DINOv3 features into a shared object representation, which is projected into a sparse prompt. This representation further guides dynamic local aggregation of DINOv3 features to refine latent-derived spatial features for dense prompt construction. SAM2 integrates these complementary prompts with its own video features to produce accurate and complete target masks while preserving the referring semantics encoded in the generated latents. Extensive experiments on multiple RVOS benchmarks demonstrate that SGG achieves state-of-the-art performance.
