---
title: "Evolving Loop Programs: Discovering How Frozen Transformers Should Loop"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41108"
tags: ["ELP", "循环程序", "免训练推理"]
---

# Evolving Loop Programs: Discovering How Frozen Transformers Should Loop

提出ELP，用LLM离线搜索冻结Transformer的循环推理程序，图像任务获5.19倍FLOPs加速。

[阅读原文](https://arxiv.org/abs/2611.41108)

## 内容

arXiv:2611.41108v1 Announce Type: new
Abstract: Reusing transformer blocks through loops can improve pretrained models without updating their weights. However, useful loops require coordinated choices about which blocks repeat, how hidden states evolve, and when computation is reused. We introduce Evolving Loop Programs (ELP), an offline LLM-based method for discovering executable inference programs with favorable quality-compute trade-offs. The search jointly edits loop structure, state-update dynamics, and execution controls, including sampling schedules, guidance, and intermediate-state reuse. The LLM writes diagnostic code and combines observations of model behavior with accumulated development evaluations to guide these edits. We retain nondominated programs for different operating priorities, then freeze their code and parameters. During deployment, these programs execute their loops without further calls to the search LLM. Experiments span image, video, and text using separately searched programs. For images, diffusion transformers trained with and without loops achieve better quality-compute trade-offs. A selected RAE program improves GenEval and DPG-Bench with a $5.19\times$ FLOPs speedup over standard unlooped inference. On Looped-DiT, both improve at equal or lower compute than native inference with matched sampling steps. For video, frozen programs improve long-video consistency across LongLive and Self-Forcing without weight updates. To the best of our knowledge, this is the first empirical validation of training-free transformer-block looping in pretrained video world models. For text, programs improve aggregate reasoning accuracy on Qwen3-4B. Our code will be released.
