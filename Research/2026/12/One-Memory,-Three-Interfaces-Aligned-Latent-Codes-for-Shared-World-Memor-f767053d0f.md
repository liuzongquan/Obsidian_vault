---
title: "One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05638"
tags: ["BindGram", "世界模型", "跨接口记忆"]
---

# One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit

提出BindGram对齐表示，使冻结的生成、语言与动作接口共享同一潜空间世界记忆，并给出容量干扰界。

[阅读原文](https://arxiv.org/abs/2612.05638)

## 内容

arXiv:2612.05638v1 Announce Type: new
Abstract: World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test is cross-interface transfer: memory written through one interface must be read correctly through another. Two results delimit when this is possible. A capacity-interference lower bound shows that below a critical code budget no encoder can drive all three interface distortions to zero; interference is moved, never removed. A transfer bound shows that cross-interface error is at most the adapter's Lipschitz constant times the write-alignment residual, and is tight. In a controlled synthetic domain, constraining the write side raises cross-interface consistency from chance to 0.94, while an unconstrained shared store reaches only 0.43. We also evaluate on embodied generation, question answering and manipulation benchmarks.
