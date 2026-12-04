---
title: "GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05871"
tags: ["GenesisPi", "空间推理", "双向注意力"]
---

# GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning

提出GenesisPi基于Qwen3.5的具身空间推理模型，PBA并行解码坐标，27B十基准平均79.0。

[阅读原文](https://arxiv.org/abs/2612.05871)

## 内容

arXiv:2612.05871v1 Announce Type: new
Abstract: Embodied spatial reasoning requires vision-language models to interleave language with visual grounding primitives such as points, boxes, and trajectories. Autoregressive decoding produces these primitives one coordinate at a time, so each coordinate is committed before the rest of its primitive has been modeled and decoding steps grow with primitive length. Recent methods let these coordinates attend to each other by editing the attention mask. Hybrid backbones such as Qwen3.5, however, interleave gated linear-attention layers with full attention at a 3:1 ratio, and the linear-attention layers carry a recurrent state rather than an attention matrix, so mask editing leaves three quarters of the layers causal. We present GenesisPi, 4B, 9B, and 27B embodied spatial reasoning models built on Qwen3.5. Its Primitive Bidirectional Attention (PBA) edits the mask in full-attention layers and, in Gated DeltaNet layers, rewrites the query of each coordinate position so that it exactly reads the state at the end of its primitive, with no additional parameters or extra recurrent pass. All coordinates of a primitive are then predicted in one parallel step. To unify tasks with different output formats, Spatial Multi-Teacher On-Policy Distillation (Spatial MOPD) first transfers localization knowledge from a grounding teacher through a forward-KL warm-up, then distills task-specialized teachers into one student on its own rollouts. For the 4B model, PBA reduces generation time from 320 ms with autoregressive coordinate decoding to 110 ms (2.9 times) while improving ScanRefer and RefSpatial-Bench by 4.4 and 7.0 points, and extending bidirectionality to linear-attention layers adds 1.3 and 3.5 points over mask editing alone. GenesisPi-27B averages 79.0 across ten spatial understanding and reasoning benchmarks, 6.1 points above GPT 6 Astra.
