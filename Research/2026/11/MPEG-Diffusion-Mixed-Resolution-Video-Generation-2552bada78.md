---
title: "MPEG-Diffusion: Mixed-Resolution Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12069"
tags: ["混合分辨率", "视频生成", "4.8倍加速"]
---

# MPEG-Diffusion: Mixed-Resolution Video Generation

提出MPEG-Diffusion混合分辨率视频生成，仅处理30%全分辨率token并在Wan2.1上提速4.8倍。

[阅读原文](https://arxiv.org/abs/2611.12069)

## 内容

arXiv:2611.12069v1 Announce Type: new
Abstract: Video diffusion transformers (DiTs) generate realistic videos, but their heavy computational cost limits broader real-world applications. Mixed-resolution generation reduces this cost by generating the visually important region at high resolution (HR) and the rest at low resolution (LR), yet existing methods suffer a severe quality drop on videos and require knowing the HR region in advance. We show that these failures are not inherent to mixed resolution, and propose $\textbf{MPEG-Diffusion}$ to address their three root causes: (1) dual-resolution attention to mitigate the curse of mixed resolution, where each query reads the K/V of its own resolution, (2) a mixed-resolution decoder to blend the HR and LR latents before decoding and resolve distortion, and (3) a self-selected HR region using the DiT's knowledge to find the visually important region without requiring it in advance. Processing only $30\%$ of full-resolution tokens, MPEG-Diffusion speeds up denoising by $4.8\times$ on Wan2.1 14B ($3.8\times$ on 1.3B), outperforming prior methods on nearly every metric. In the user study, we demonstrate the high quality of MPEG-Diffusion, with raters preferring it over prior mixed-resolution methods in over $90\%$ of pairs and rating it close to full resolution.
