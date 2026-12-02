---
title: "ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37688"
tags: ["ViFCLIP", "视频文本对齐", "细粒度检索"]
---

# ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment

提出ViFCLIP用帧级token与子描述对齐，零样本文本视频检索达SOTA。

[阅读原文](https://arxiv.org/abs/2611.37688)

## 内容

arXiv:2611.37688v2 Announce Type: replace
Abstract: Video-text representation learning has shown promising capabilities in many multi-modal applications. Current methods follow the de-facto vision-text alignment during pre-training, allowing a shared representation. However, video-text alignment methods train on coarse-grained text description, resulting in weak representations for detailed, fine-grained descriptions. While some approaches tried to incorporate long captions for learning fine-grained representations, they only rely on a global video-text alignment, failing to effectively capture such fine-grained details. To address this issue, we propose ViFCLIP, a video-text model trained with fine-grained video-text alignment. Our model integrates learnable frame-tokens, allowing a fine-grained visual representation beyond the global video representation. We also adopt a subcaption sampling strategy that generates diverse and multi-granular fine-grained textual supervision extracted from detailed captions. Finally, our fine-grained alignment method relies on a token-to-token interaction where each subcaption is aligned with its most similar frame-token. Our model shows SOTA results on many zero-shot text-to-video retrieval datasets against prior video-text dual encoders and MLLM models. Project page: https://uliege-viulab.github.io/vifclip.
