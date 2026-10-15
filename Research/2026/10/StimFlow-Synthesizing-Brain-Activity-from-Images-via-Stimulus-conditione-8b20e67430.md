---
title: "StimFlow: Synthesizing Brain Activity from Images via Stimulus-conditioned Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15341"
tags: ["StimFlow", "fMRI合成", "流匹配"]
---

# StimFlow: Synthesizing Brain Activity from Images via Stimulus-conditioned Flow Matching

提出StimFlow在原生体素空间用条件流匹配合成fMRI响应，单样本皮尔逊相关达0.371。

[阅读原文](https://arxiv.org/abs/2610.15341)

## 内容

arXiv:2610.15341v1 Announce Type: cross
Abstract: The inherent variability of fMRI responses across trials encourages a generative view of the stimulus-to-response mapping. Prior generative encoders often operate in compressed latent spaces and condition predominantly on semantic features, which provide limited low-level cues for early visual cortex. We propose StimFlow, which synthesizes fMRI directly in native voxel space using conditional flow matching with a linear path. This design aligns training and inference distributions, enabling competitive performance with a single sample and reducing reliance on averaging. To match the visual hierarchy, StimFlow combines structural DINOv2 features with semantic CLIP features, which prove complementary along the cortical processing stream. With a single sample, StimFlow achieves a per-voxel Pearson correlation of 0.371, matching baselines that average five draws. Generation in voxel space allows direct ROI analysis and concept localization without a decoder. Furthermore, it recovers over half of full-data performance from just one hour of scans, supporting efficient cross-subject adaptation.
