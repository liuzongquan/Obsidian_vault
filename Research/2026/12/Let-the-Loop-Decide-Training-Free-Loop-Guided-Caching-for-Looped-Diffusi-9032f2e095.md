---
title: "Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02451"
tags: ["LoopCache", "扩散缓存", "Looped DiT"]
---

# Let the Loop Decide: Training-Free Loop-Guided Caching for Looped Diffusion Transformers

提出免训练缓存方法LoopCache，由循环更新自适应决定预热时机，在3.5-4.8倍加速下保真度更优。

[阅读原文](https://arxiv.org/abs/2612.02451)

## 内容

arXiv:2612.02451v1 Announce Type: new
Abstract: Larger diffusion transformers (DiTs) generate higher-quality images at the cost of many more parameters. Looped DiTs avoid this by running a shared group of blocks several times per sampling step. However, their sampling remains slow, since every step runs the full network, including several passes of the shared blocks. Training-free caching methods typically reuse cached results after a warm-up of full steps fixed for all prompts, but on Looped-DiT, we find that different images need different numbers of warm-up steps, so a fixed warm-up wastes full steps on some images and is insufficient for others. We thus propose $LoopCache$, a training-free caching method that lets the loop decide when caching starts. Its adaptive warm-up monitors the loop update, i.e. the total change made by the loop passes, and ends once this update settles. Compared with the output change monitored by existing methods, the loop update better separates images that need a long warm-up from those that need a short one. After the warm-up, a drift-corrected velocity cache reuses the velocity on the skipped steps, which is more accurate than the commonly reused residual, and at each refresh applies a correction that adds back the displacement these steps missed. Neither component requires extra forward passes. At $3.5\times$ and $4.8\times$ speed-ups, LoopCache generates images closer to the full model's than existing caching methods and keeps over 99% of the original average score.
