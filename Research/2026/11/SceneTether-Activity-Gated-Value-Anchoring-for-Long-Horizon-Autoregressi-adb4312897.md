---
title: "SceneTether: Activity-Gated Value Anchoring for Long-Horizon Autoregressive Image Animation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28134"
tags: ["SceneTether", "图像动画", "注意力读取"]
---

# SceneTether: Activity-Gated Value Anchoring for Long-Horizon Autoregressive Image Animation

提出免训练注意力读取策略SceneTether，在长时图像动画中锚定静态场景并保留自然运动。

[阅读原文](https://arxiv.org/abs/2611.28134)

## 内容

arXiv:2611.28134v1 Announce Type: cross
Abstract: Long-horizon image animation must keep the scene fixed while natural material (e.g., water, smoke, or fire) continues to move. Autoregressive video generators read recent frames for temporal continuity, but this history also carries accumulated appearance errors, and sparsifying it disrupts motion. We introduce SceneTether, a training-free attention-read policy that keeps where attention reads recent memory but changes what appearance that memory returns. SceneTether keeps every key of the newest latent, blends its low-activity values toward co-located source-image values, and leaves high-activity values untouched so motion can evolve; an activity map estimated from the first generated latents and then frozen decides where to blend. It adds no denoising evaluations and leaves the cache-update rule unchanged. On a Causal Forcing++ generator, SceneTether raises source-support PSNR by 5.15 dB over its framewise Echo host across two seeds with 1.5x its late activity, and by 7.31 dB over spatial Echo-Forcing on a preselected four-minute subset. At equal recent-memory coverage, value anchoring alone adds 8.14 dB. A post-hoc pixel composite with the same map matches static fidelity but retains nearly twice the moving-region color drift, and viewers in a small blinded study preferred SceneTether for its natural scene and motion preservation. Project page: https://minar09.github.io/scenetether/
