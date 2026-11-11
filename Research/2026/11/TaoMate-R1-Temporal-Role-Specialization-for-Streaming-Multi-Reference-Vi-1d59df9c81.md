---
title: "TaoMate-R1: Temporal Role Specialization for Streaming Multi-Reference Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14307"
tags: ["TaoMate-R1", "多参考视频", "流式生成"]
---

# TaoMate-R1: Temporal Role Specialization for Streaming Multi-Reference Video Generation

提出TaoMate-R1，按场景建立与延续分配LoRA适配器，降低流式多参考视频生成边界跳变。

[阅读原文](https://arxiv.org/abs/2611.14307)

## 内容

arXiv:2611.14307v1 Announce Type: new
Abstract: Streaming multi-reference video generation establishes a scene from specified people and objects, then continues it under changing instructions. We introduce TaoMate-R1, a streaming multi-reference generator that organizes adaptation parameters through temporal role specialization. It assigns separate low-rank adapters to scene establishment and continuation on a frozen backbone. Each adapter performs both denoising and context writing for its role; Self Gradient Forcing jointly trains the roles through the history they construct. This allocation contrasts with operation-based specialization, which separates denoising from context writing across all chunks. A fixed-replay gradient analysis characterizes the update directions admitted by the two sharing schemes. On 32 multi-reference cases, we compare the schemes at the same two-adapter budget. Across ten approximately two-minute streams with changing instructions and shared teacher-audio conditioning, TaoMate-R1 reduces the mean boundary luminance jump from 1.96 to 0.613, with higher boundary feature similarity. It also achieves higher mean CLIP and DINO temporal similarity across short interactions, long streams, and public reference compositions. These results support grouping adaptation parameters by scene establishment and continuation for streaming multi-reference generation. Our code and model are released at https://github.com/TaoLiveAIGC/TaoMate-H3.
