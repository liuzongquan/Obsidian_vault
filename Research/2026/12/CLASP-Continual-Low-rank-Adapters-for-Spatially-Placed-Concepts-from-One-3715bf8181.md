---
title: "CLASP: Continual Low-rank Adapters for Spatially Placed Concepts from One Hypernetwork"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.01331"
tags: ["CLASP", "持续个性化", "超网络"]
---

# CLASP: Continual Low-rank Adapters for Spatially Placed Concepts from One Hypernetwork

用单个固定规模超网络按任务嵌入生成LoRA与位置token，实现无回放的持续概念个性化，内存不随概念数增长。

[阅读原文](https://arxiv.org/abs/2610.01331)

## 内容

arXiv:2610.01331v2 Announce Type: replace
Abstract: Continual personalization of text-to-image diffusion models requires learning new concepts in sequence while retaining earlier ones, without access to their training data. Existing methods either forget or store parameters for every concept, so their memory footprint, and with LoRA fusion also their inference cost, grows with the stream. We propose a rehearsal-free approach in which a single fixed-size hypernetwork generates the low-rank adaptation of a frozen diffusion model for every concept from a task embedding. Instead of storing a new LoRA for each concept, we regularize the network in its output space, so the LoRAs it generates for earlier concepts stay stable. The same network generates placement tokens, which let a user-given bounding box position the concept without per-concept spatial modules. Its parameter count is therefore independent of the number of concepts. On the ten concepts of the CIFC benchmark with SD-1.5, our method improves image alignment over CIDM at matched text alignment, forgets 0.006 DINO against 0.023, generates LoRAs that preserve identity better than LoRAs trained independently for each concept, and places every object concept in the requested quadrant. On SDXL, it trails the published CIDM result by 2.6 points of image alignment. On streams extended to one hundred concepts, the first ten concepts lose 0.060 DINO after fifty tasks, against 0.165 for LwF.
