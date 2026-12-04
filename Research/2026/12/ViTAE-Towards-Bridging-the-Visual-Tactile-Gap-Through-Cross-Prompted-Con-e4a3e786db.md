---
title: "ViTAE: Towards Bridging the Visual-Tactile Gap Through Cross-Prompted Context Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04844"
tags: ["ViTAE", "视触觉预训练", "跨提示预测"]
---

# ViTAE: Towards Bridging the Visual-Tactile Gap Through Cross-Prompted Context Prediction

ViTAE结合掩码数据建模与跨提示上下文预测，缓解视觉与触觉图像的空间不一致，多项下游任务表现优异。

[阅读原文](https://arxiv.org/abs/2612.04844)

## 内容

arXiv:2612.04844v1 Announce Type: new
Abstract: Learning coordinated and complementary visual-tactile representations is essential for robots to interact with the physical world. Existing multimodal self-supervised learning relies on inter-modal global information alignment or intra-modal semantic structures reconstruction. However, inherent spatial inconsistencies exist between visual and tactile images impede cross-modal semantic alignment, which remains under-explored in existing methods. To address this issue, we present Visual-Tactile masked AutoEncoder (ViTAE) by collaborating masked data modeling with a challenge pretext task, called cross-prompted context prediction. The task takes source modality to predict the target modality conditioned on contextual prompts in latent space, thereby enhancing implicit spatial interaction between vision and touch. ViTAE constructs an architecture with the encoder followed by parallel decoder and predictor branches. For masked data modeling, it extends uni-modal encoder-decoder to multimodal for reconstructing masked raw visual and tactile images. For cross-prompted context prediction, a predictor takes patch latent from the encoder, conditioned on learnable queries and contextual prompts, to predict patches latent of the target modality. Experimental results demonstrate that ViTAE achieves competitive performance on extensive visual-tactile downstream tasks.
