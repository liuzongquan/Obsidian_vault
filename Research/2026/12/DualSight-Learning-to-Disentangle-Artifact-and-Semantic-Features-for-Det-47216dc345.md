---
title: "DualSight: Learning to Disentangle Artifact and Semantic Features for Detection of Diffusion-Generated Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01533"
tags: ["DualSight", "扩散图像检测", "CLIP"]
---

# DualSight: Learning to Disentangle Artifact and Semantic Features for Detection of Diffusion-Generated Images

提出双分支架构DualSight，解耦语义线索与生成伪影，在OpenSDI基准平均F1较SOTA提升超10个百分点且少样本下仍超80%。

[阅读原文](https://arxiv.org/abs/2612.01533)

## 内容

arXiv:2612.01533v1 Announce Type: new
Abstract: Recent advances in AI-based image generation, particularly in diffusion-based methods, have produced powerful and easily-accessible tools that can be exploited for misinformation and fraud. Detecting diffusion-generated and -inpainted images, especially from rapidly evolving latent diffusion models (LDMs), remains highly challenging due to their ability to produce photorealistic forgeries. We present DualSight, a parallel architecture that disentangles semantic cues from generation artifacts through a dual-branch encoder and a progressive local-to-global feature decoder. The semantic branch leverages a CLIP-pretrained vision encoder fine-tuned via low-rank adaptation, ensuring strong generalization to unseen diffusion models. The artifact branch employs a hierarchical encoder trained on a content-agnostic image representation using static filters, capturing subtle generation artifacts. On the OpenSDI benchmark, DualSight surpasses the recent state-of-the-art by over 10% absolute mean F1 score. Moreover, our method demonstrates excellent performance in limited-data settings, reaching over 80% accuracy using only 5% of the training data. Our code is publicly available at https://github.com/CeMOS-IS/dualsight.
