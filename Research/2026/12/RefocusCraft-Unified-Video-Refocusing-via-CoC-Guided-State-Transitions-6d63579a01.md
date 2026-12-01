---
title: "RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39933"
tags: ["RefocusCraft", "视频重聚焦", "扩散模型"]
---

# RefocusCraft: Unified Video Refocusing via CoC-Guided State Transitions

提出RefocusCraft用源与目标弥散圆引导视频扩散，一步生成时间一致的散景、去模糊和重聚焦视频。

[阅读原文](https://arxiv.org/abs/2611.39933)

## 内容

arXiv:2611.39933v1 Announce Type: new
Abstract: Post-capture video refocusing enables flexible control over focus and depth of field. However, image-based methods struggle to maintain temporal consistency when applied frame by frame, while two-stage video pipelines can introduce redundant restoration and propagate errors through an all-in-focus intermediate. We propose RefocusCraft, a unified one-step framework for efficient and temporally coherent video refocusing. Our key idea is to model refocusing as local transitions between source and target defocus states, jointly supporting detail recovery, blur synthesis, and appearance preservation within the same video. Guided by signed source and target circle-of-confusion (CoC) maps, our framework adapts a pretrained video diffusion model to directly generate the refocused video without explicit all-in-focus reconstruction. To align feature interactions with these transitions, we introduce two complementary attention mechanisms. Transition-compatible self-attention aggregates generation features with similar source and target defocus states, while defocus-compatible cross-attention selectively reuses source features to support the desired defocus transitions. Source-conditioned decoding further incorporates fine-grained input features to preserve textures and object boundaries. Experiments on our synthetic and real-world datasets demonstrate strong visual fidelity and temporal coherence across bokeh rendering, defocus deblurring, and refocusing.
