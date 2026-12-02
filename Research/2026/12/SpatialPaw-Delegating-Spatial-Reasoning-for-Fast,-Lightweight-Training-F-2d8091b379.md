---
title: "SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02447"
tags: ["SpatialPaw", "空间推理", "免训练Agent"]
---

# SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents

提出免训练空间推理框架SpatialPaw，将3D计算外包给模块，4B骨干七个基准第一且快2.7至7.1倍。

[阅读原文](https://arxiv.org/abs/2612.02447)

## 内容

arXiv:2612.02447v1 Announce Type: cross
Abstract: Multi-step spatial agents achieve strong 3D/4D reasoning by planning and writing tool-calling code across turns, yet this iterative loop incurs heavy multi-turn decoding and tool latency even on large models, and struggles on lightweight vision-language models (VLMs) due to unrecovered code errors, repeated perception calls, and misread visual outputs. We propose SpatialPaw, a training-free agentic framework that delegates 3D spatial computation from the VLM to external modules, replacing multi-turn code generation with direct answering from compact text. Given a question, the VLM selects the relevant objects, keyframes, and viewpoint, whose 3D positions and motion are then computed and summarized in a compact text graph. The VLM prefills the video, question, and text graph only once and reuses the resulting KV cache to generate multiple answers in parallel for majority voting, substantially reducing redundant computation and inference latency. Without any training, SpatialPaw generalizes across model families and backbones from 0.8B to 125B. With a 4B backbone, it ranks first across seven benchmarks, outperforming spatially fine-tuned models and training-based agents while running 2.7x-7.1x faster than training-free agents, and at 125B it achieves accuracy competitive with recent multi-step agents while running up to 10.6x faster.
