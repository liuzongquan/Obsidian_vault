---
title: "SpecWM: Turning Verification into Refinement for Streaming World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26211"
tags: ["SpecWM", "流式世界模型", "1.63倍加速"]
---

# SpecWM: Turning Verification into Refinement for Streaming World Models

提出免训练推理框架SpecWM，用目标潜速度场验证草稿块，1.63倍加速下导航评分从75.99升至85.63。

[阅读原文](https://arxiv.org/abs/2611.26211)

## 内容

arXiv:2611.26211v1 Announce Type: new
Abstract: Recently, video world models have advanced interactive generation, with large models offering higher quality and smaller models enabling faster inference. Existing speculative methods combine their strengths through fast draft generation and selective target regeneration guided by rewards on decoded frames. However, verification covers only the external scorer's evaluation dimensions and adds decoding and scoring costs. Moreover, these scores provide no correction, requiring costly target regeneration for rejected drafts. To address these limitations, we propose Speculative World Model (SpecWM), a unified, training-free inference framework for streaming world models. It verifies draft chunks using the target's latent velocity field. Verification also yields a reusable correction; two thresholds select Accept, Refine, or Reject. Specifically, one-step refinement reuses it to improve perceptual quality, while three-step refinement strengthens camera following and trajectory consistency. These findings motivate transition-aware refinement. On WBench Navigation, SpecWM improves visual quality at 1.63$\times$ speedup over the target and raises NavScore from the draft's 75.99 to 85.63, achieving the best quality-speed-control trade-off. Additionally, our LongSpecBench shows sustained quality and control over long, multi-turn rollouts, while experiments on Hy-Nomas validate SpecWM across backbones and denoising budgets.
