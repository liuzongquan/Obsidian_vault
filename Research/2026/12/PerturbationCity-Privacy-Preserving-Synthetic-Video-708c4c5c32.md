---
title: "PerturbationCity: Privacy-Preserving Synthetic Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05222"
tags: ["PerturbationCity", "差分隐私", "合成视频"]
---

# PerturbationCity: Privacy-Preserving Synthetic Video

提出视频不可区分性差分隐私定义与骨架随机替换方法并实现于合成视频系统，epsilon=8时人数统计相对误差由22-65%降至8%以下。

[阅读原文](https://arxiv.org/abs/2612.05222)

## 内容

arXiv:2612.05222v1 Announce Type: cross
Abstract: For privacy, videos used for person tracking should be deleted after use, yet there is demand to retain parts of them for secondary purposes such as behavior analysis. However, the privacy provided by blurring or skeletonization is hard to quantify, and gait recognition can identify individuals even from skeletons. We introduce Video-Indistinguishability, a video-specific instance of differential privacy, and propose a method that, with a fixed probability, replaces each person skeleton in a released video segment with that of a person sampled uniformly at random from the entire video. Thus, even if an individual is identified from a skeleton, they can plausibly deny having been at the location at the time of recording, while the motion of each skeleton is preserved. We implement the method in \textsc{PerturbationCity}, a synthetic video generation system, and prove that it satisfies $\epsilon$-Video-Indistinguishability. Experiments on the PRW dataset show that the relative errors in person counts decrease from about 22--65\% at $\epsilon = 1$ to below 8\% at $\epsilon = 8$. Compared with releasing counts by the Laplace mechanism under the same guarantee, the synthetic video is less accurate for a few pre-specified aggregates but more accurate for per-frame counts, and it also supports behavior analysis.
