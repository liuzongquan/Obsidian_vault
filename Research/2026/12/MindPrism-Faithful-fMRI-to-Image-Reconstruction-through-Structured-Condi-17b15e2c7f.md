---
title: "MindPrism: Faithful fMRI-to-Image Reconstruction through Structured Conditioning and Initialization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05150"
tags: ["fMRI重建", "MindPrism", "频率初始化"]
---

# MindPrism: Faithful fMRI-to-Image Reconstruction through Structured Conditioning and Initialization

MindPrism用结构化视觉条件与频率分离初始化实现fMRI到图像重建，自然场景数据集十项指标全最优。

[阅读原文](https://arxiv.org/abs/2612.05150)

## 内容

arXiv:2612.05150v1 Announce Type: new
Abstract: While recent generative models have enabled highly realistic image reconstruction from functional magnetic resonance imaging (fMRI), these models frequently generate plausible hallucinations that miss the precise objects and regional content of the original stimulus. To bridge the gap between realism and faithful stimulus recovery, we propose MindPrism. Our framework addresses this challenge through two key innovations: structured visual conditioning and frequency-aware generation. First, MindPrism decomposes the semantic condition into overall scene semantics, decoded through readable and correctable coarse-to-fine categories, and spatially specific token residuals, capturing both what objects are present and where they are located. Second, we introduce Frequency Split Initialization, which selectively attenuates low-frequency noise applied to the decoded low-level latent. This preserves recovered composition and color cues without sacrificing the generative prior's ability to refine high-frequency details. Extensive experiments on the Natural Scenes Dataset demonstrate that MindPrism achieves state-of-the-art performance across all ten quantitative metrics. Furthermore, test-time interventions validate that our token residuals explicitly govern spatial object placement, confirming MindPrism's highly interpretable and structurally faithful decoding capabilities.
