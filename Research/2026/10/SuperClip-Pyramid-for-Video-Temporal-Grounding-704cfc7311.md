---
title: "SuperClip Pyramid for Video Temporal Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26925"
tags: ["SCVTG", "SuperClip金字塔", "视频时序定位"]
---

# SuperClip Pyramid for Video Temporal Grounding

提出多尺度SuperClip金字塔与时间自适应核的视频时序定位方法SCVTG，在五个基准上取得最佳性能。

[阅读原文](https://arxiv.org/abs/2610.26925)

## 内容

arXiv:2610.26925v1 Announce Type: new
Abstract: With the rapid expansion of online video content, video temporal grounding has become essential for localizing moments based on user-specific queries, comprising two subtasks: moment retrieval (MR) and highlight detection (HD). While recent approaches adopt DETR-style decoders or temporal pyramid architectures, they rely on single-scale feature maps or uniformly downsampled representations, limiting their ability to capture semantic boundaries and variable-length events. In this paper, we present SuperClip Video Temporal Grounding (SCVTG) built on a multi-scale temporal hierarchy that better captures distinctive events at various granularities. SCVTG constructs a SuperClip pyramid by grouping adjacent clips into semantically coherent segments, termed SuperClips. Further, to aggregate these SuperClips having variable duration and temporal location, we introduce a temporally adaptive kernel that aggregates SuperClips through temporally conditioned weights, enabling flexible aggregation. On top of this, we design relative saliency losses to guide the model in learning inter-clip importance, enhancing its ability to distinguish relevant events. Extensive experiments show that SCVTG achieves the best performance across five video temporal grounding benchmarks with promising gains.
