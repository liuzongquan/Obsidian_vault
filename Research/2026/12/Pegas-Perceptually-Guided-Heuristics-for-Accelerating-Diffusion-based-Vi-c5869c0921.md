---
title: "Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40169"
tags: ["Pegas", "注视引导", "视频扩散加速"]
---

# Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming

提出注视引导的扩散视频流式生成加速方法，单卡L40S加速1.85倍并降低峰值显存。

[阅读原文](https://arxiv.org/abs/2611.40169)

## 内容

arXiv:2611.40169v1 Announce Type: cross
Abstract: Autoregressive video diffusion models enable streaming video generation but face substantial computational and memory costs that limit their efficiency and output resolution. Existing approaches commonly allocate resources uniformly across the visual field, overlooking the spatially varying sensitivity of human perception. We present Pegas, a perceptually guided heuristic for accelerating diffusion-based video streaming that allocates computation and memory throughout a frozen streaming video generator based on the viewer's gaze. Pegas integrates three key components: (1) gaze-guided generation that focuses late denoising steps near the gaze and caches past tokens according to perceptual importance; (2) foveated super-resolution that selectively refines gaze-centered regions while preserving global context through full-frame attention; (3) foveated decoding that reduces peripheral reconstruction costs through spatially adaptive resolution. To accommodate continuously changing gaze during streaming generation, we further introduce incremental super-resolution that dynamically updates refinement regions using the latest gaze measurements. Evaluated on an Ultra Flash backbone across 158 prompts with simulated human eye movements, Pegas achieves a 1.85x speed-up on one L40S and reduces mean peak memory from 32.8 to 21.7 GB at 1K. In a separate user study under central fixation, viewers rated Balanced level with Ultra Flash (+0.03 JOD) in overall quality and well above a uniform baseline at the same throughput.
