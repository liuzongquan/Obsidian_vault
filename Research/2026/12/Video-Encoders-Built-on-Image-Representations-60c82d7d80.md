---
title: "Video Encoders Built on Image Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06616"
tags: ["视频编码器", "图像表征", "Token压缩"]
---

# Video Encoders Built on Image Representations

提出先独立编码帧再联合保留源Token的图像优先视频编码路径，在13个基准上用28%至35%视觉Token保持可比准确率。

[阅读原文](https://arxiv.org/abs/2610.06616)

## 内容

arXiv:2610.06616v2 Announce Type: replace
Abstract: We find that a simple encoding order is effective for the evaluated Qwen video-language models: independently encode frames, then jointly retain their source tokens. Across 13 benchmarks and three backbones, this training-free image-first pathway maintains comparable Full Image aggregate accuracy using 28%-35% of its visual tokens. Framewise candidates remain separately selectable until a question- aware budget is applied. Frame quotas and within-frame DPP diversity allocate this budget; a temporal correspondence earns a reward only when both endpoints survive. Selected vectors remain unmerged, with positions and intermediate streams gathered by the same source indices. On Qwen3-VL-8B, the selector improves over FastVID by 2.78 points on a common Image pool, and over additive endpoint rewards by 1.44 points with kernels and the graph fixed. Single-H200 E2E latency falls from 516.4 to 314.9 ms under EOS-terminated generation. An optional refiner adds context at unchanged output length.
