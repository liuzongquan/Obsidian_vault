---
title: "GenDSR: Transferring Representations from Video Generation Models for Dynamic Spatial Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41314"
tags: ["动态空间推理", "视频生成模型", "DSR-Bench"]
---

# GenDSR: Transferring Representations from Video Generation Models for Dynamic Spatial Reasoning

把视频生成模型中间表征经原始与差分双分支门控注入VLM，DSR-Bench达67.2%刷新最优。

[阅读原文](https://arxiv.org/abs/2610.41314)

## 内容

arXiv:2610.41314v1 Announce Type: cross
Abstract: Dynamic spatial reasoning is essential for connecting visual intelligence to thephysical world, yet remains challenging for vision-language models (VLMs), which must preserve scene state while tracking how spatial relations evolve over time. Meanwhile, video generation models (VGMs), trained to synthesize temporally coherent world dynamics, offer a rich source of spatiotemporal representations. We present GenDSR, a framework that transfers intermediate representations from VGM into VLM for dynamic spatial reasoning. Rather than treating a VGM feature as a monolithic prior, GenDSR constructs two complementary branches: a raw branch preserving holistic generative context and a delta branch emphasizing temporal variation. Task-conditioned tokenwise gates then fuse both signals and inject the result into the native visual representation. On DSR-Bench, GenDSR achieves 67.2%, surpassing the previous best result and establishing a new state of the art.
