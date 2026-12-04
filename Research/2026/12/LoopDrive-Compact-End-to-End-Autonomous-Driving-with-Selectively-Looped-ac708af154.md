---
title: "LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06316"
tags: ["LoopDrive", "循环Transformer", "端到端驾驶"]
---

# LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers

研究循环Transformer在端到端驾驶各模块的作用，发现对感知与轨迹生成有效而评分模块无效，据此提出紧凑架构LoopDrive并用DINOv2蒸馏两阶段训练。

[阅读原文](https://arxiv.org/abs/2612.06316)

## 内容

arXiv:2612.06316v1 Announce Type: new
Abstract: End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce model size and inference cost without sacrificing driving performance. Taking a strong Transformer-based driving architecture as our testbed, we systematically introduce looping into its perception, trajectory generation, and trajectory scoring modules. We find that looping is effective for perception and trajectory generation, reducing model size and computation while retaining competitive driving performance. Surprisingly, the same strategy does not help the trajectory scorer and slightly lowers driving performance. This asymmetry may reflect the nature of the underlying computation: perception and trajectory generation iteratively refine representations, whereas scoring involves several different judgments that a single shared block may not serve equally well. We further find that directly adapting a pretrained vision backbone to a looped architecture yields worse driving performance than distilling it first. We therefore adopt a two-stage training strategy: first distilling pretrained DINOv2 features into the looped encoder, then adapting it to driving with lightweight LoRA parameters while keeping the distilled backbone frozen. Together, these findings lead to LoopDrive, a compact end-to-end driving architecture with selectively looped Transformers that achieves a better model-size-compute-performance trade-off. Beyond model compression, our study reveals that the benefit of looping depends on each module's computational role, providing a practical principle for designing compact autonomous driving models.
