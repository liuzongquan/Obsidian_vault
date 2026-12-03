---
title: "Image-First Video Encoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06616"
tags: ["图像优先", "视频编码", "Qwen-VL"]
---

# Image-First Video Encoding

提出免训练图像优先编码路径，先独立编码帧再联合保留源token，在13个基准和三个骨干上用28%-35%视觉token保持接近全图聚合精度，并降低延迟。

[阅读原文](https://arxiv.org/abs/2610.06616)

## 内容

arXiv:2610.06616v3 Announce Type: replace
Abstract: We find that a simple encoding order is effective for the evaluated Qwen video-language models: independently encode frames, then jointly retain their source tokens. Across 13 benchmarks and three backbones, this training-free image-first pathway maintains comparable Full Image aggregate accuracy using 28%-35% of its visual tokens. Framewise candidates remain separately selectable until a question- aware budget is applied. Frame quotas and within-frame DPP diversity allocate this budget; a temporal correspondence earns a reward only when both endpoints survive. Selected vectors remain unmerged, with positions and intermediate streams gathered by the same source indices. On Qwen3-VL-8B, the selector improves over FastVID by 2.78 points on a common Image pool, and over additive endpoint rewards by 1.44 points with kernels and the graph fixed. Single-H200 E2E latency falls from 516.4 to 314.9 ms under EOS-terminated generation. An optional refiner adds context at unchanged output length.
