---
title: "ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37282"
tags: ["ZEGO", "自我中心视频", "操作数据集"]
---

# ZEGO: Large-Scale Egocentric Human Manipulation Video Curation from Unconstrained Web Videos

构建ZEGO大规模自我中心操作视频数据集，从无约束网络视频筛选并标注数百万片段。

[阅读原文](https://arxiv.org/abs/2611.37282)

## 内容

arXiv:2611.37282v1 Announce Type: new
Abstract: Large-scale egocentric human manipulation video provides essential physical interaction priors for embodied intelligence and vision-language-action (VLA) pretraining. Although open web videos span diverse chores, crafts, and repairs, clean continuous manipulation is scarce---diluted by non-manipulative footage, narration, and rapid cuts, while tool occlusions and blur cause single hand detectors to drop frames intermittently. We present a scalable multi-stage curation and annotation methodology for mining egocentric manipulation clips from web videos, together with the ZEGO dataset. Across $\sim$230M candidate videos queried via $\sim$900K multilingual search keywords, a sparse preview gate evaluates keyframes via heterogeneous hand-and-face voting prior to full download, discarding $\sim$96% of deduplicated candidates ($\sim$4% admitted), followed by decode-level integrity checks and neural shot-boundary partitioning ($\le$10 s cuts removed). Over 1 Hz streams, our pipeline jointly runs cascaded palm-to-landmark regression and full-frame 2D hand detection, performing same-frame instance association and confidence-weighted 2D keypoint fusion alongside face-hand detachment, dual-track occlusion tolerance, and palm-scale-normalized kinematic trimming. Multimodal large models then inspect ordered frame sequences to reject virtual/CG scenes, vehicle driving, and residual non-first-person angles while generating structured English action, object, tool, and overlay annotations. Controlled ablations show 30.7% to 238.5% higher continuous yield over single detectors. Across 6.66M admitted videos (2.07M hours), front-end curation isolates 314.5K hours of candidates at 89.71% precision ($\approx$0.54% net yield). ZEGO comprises 5,117,314 $\ge$1080p clips (39,400.16 hours) from 686,914 videos, including ZEGO-Clean, a 2,583,138-clip (21,018.85-hour) watermark- and subtitle-free single-view subset.
