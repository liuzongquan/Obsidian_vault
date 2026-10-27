---
title: "GLIMPSE: Global-Local Indexing with Multi-Precision Spectral Encoding for Explorable Video World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13706"
tags: ["GLIMPSE", "视频世界模型", "多精度坐标"]
---

# GLIMPSE: Global-Local Indexing with Multi-Precision Spectral Encoding for Explorable Video World Models

GLIMPSE用全局-局部记忆接口与多精度频带坐标提升摄像机回到原处时的场景一致性，减少投影误差导致的鬼影。

[阅读原文](https://arxiv.org/abs/2610.13706)

## 内容

arXiv:2610.13706v2 Announce Type: replace
Abstract: A camera-controlled video world model must keep a scene consistent when the camera returns to it. Memories that render stored features into the target frame can turn depth and pose errors into ghosting or duplicated structure. Positional transport avoids that resampling by relocating a historical patch's address rather than its content, but assigns full positional precision even to inaccurate projections. We present GLIMPSE, a global-local memory interface with band-wise multi-precision coordinates and geometry-conditioned spectral attenuation to reduce sensitivity to inaccurate projected addresses. Local patch memory supplies view-specific appearance, while recurrent global memory provides scene context. Footprint-guided retrieval selects historical patches under a fixed local read budget. Under matched retrieval and read budgets, GLIMPSE improves geometric correspondence and photometric consistency over deterministic positional transport.
