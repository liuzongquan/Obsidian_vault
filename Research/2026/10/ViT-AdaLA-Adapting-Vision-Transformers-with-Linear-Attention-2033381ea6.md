---
title: "ViT-AdaLA: Adapting Vision Transformers with Linear Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.16063"
tags: ["ViT-AdaLA", "线性注意力", "ViT适配"]
---

# ViT-AdaLA: Adapting Vision Transformers with Linear Attention

提出ViT-AdaLA三阶段适配方法，将预训练ViT知识迁移到线性注意力模型。

[阅读原文](https://arxiv.org/abs/2603.16063)

## 内容

arXiv:2603.16063v2 Announce Type: replace
Abstract: Vision Transformers (ViTs) based vision foundation models (VFMs) have achieved remarkable performance across diverse vision tasks, but suffer from quadratic complexity that limits scalability to long sequences. Existing linear attention approaches for ViTs are typically trained from scratch, requiring substantial computational resources, while linearization-based methods developed for large language model decoders do not transfer well to ViTs. To address these challenges, we propose ViT-AdaLA, a novel framework for effectively adapting and transferring prior knowledge from VFMs to linear attention ViTs. ViT-AdaLA consists of three stages: attention alignment, feature alignment, and supervised fine-tuning. In the attention alignment stage, we align vanilla linear attention with the original softmax-based attention in each block to approximate the behavior of softmax attention. However, residual approximation errors inevitably accumulate across layers. We mitigate this by fine-tuning the linearized ViT to align its final-layer features with a frozen softmax VFM teacher. Finally, the adapted prior knowledge is transferred to downstream tasks through supervised fine-tuning. Extensive experiments on classification and segmentation tasks demonstrate the effectiveness and generality of ViT-AdaLA over various state-of-the-art linear attention counterpart.
