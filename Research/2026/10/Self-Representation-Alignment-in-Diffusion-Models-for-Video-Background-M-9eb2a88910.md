---
title: "Self-Representation Alignment in Diffusion Models for Video Background Music Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15575"
tags: ["U-SRA", "扩散模型", "视频配乐"]
---

# Self-Representation Alignment in Diffusion Models for Video Background Music Generation

提出扩散U-Net自表示对齐U-SRA，对齐高低噪声层内部表示，提升视频背景音乐生成的同步与质量。

[阅读原文](https://arxiv.org/abs/2610.15575)

## 内容

arXiv:2610.15575v1 Announce Type: new
Abstract: Diffusion models have been widely used for various generative tasks. However, recent studies have demonstrated that the internal representations learned in the diffusion models' denoising process are insufficiently meaningful, which can hinder the generation performance. To address this, we propose a novel diffusion U-Net architecture enhanced by explicitly aligning the weaker representation from the earlier layer conditioned on higher noise with the better representation from the later layer conditioned on lower noise during training, which we use for the challenging multimodal task of video background music generation. Our diffusion U-Net Self-Representation Alignment (U-SRA) employs an alignment loss to effectively guide our diffusion model to learn good internal representations, thereby enabling it to produce higher-quality symbolic music conditioned on video features. We employ a cross-attention mechanism to synchronize music with video segments. Experiments on a benchmark video-music dataset demonstrate that the proposed U-SRA approach for video background music generation surpasses the state-of-the-art across key evaluation metrics, including video-music alignment and overall music quality.
