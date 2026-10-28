---
title: "Decoupling Consistency and Conflict across MLLM Layers for Fake News Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36569"
tags: ["多模态假新闻", "MLLM", "冲突解耦"]
---

# Decoupling Consistency and Conflict across MLLM Layers for Fake News Detection

提出MLCCD从MLLM不同层抽取并解耦一致性与冲突证据，三个基准上优于现有假新闻检测方法。

[阅读原文](https://arxiv.org/abs/2610.36569)

## 内容

arXiv:2610.36569v1 Announce Type: cross
Abstract: The trustworthiness of Web content faces a growing threat from multimodal fake news. Real news usually shows aligned image-text semantics, while fake news often contains a few conflicts at varying levels, such as mismatches in objects, scenes, events, and claims. However, existing methods usually treat consistency and conflict in a coarse and static way, limiting their ability to capture sparse conflicts and adapt to varying conflict levels. Inspired by the distinct knowledge encoded across layers in large language models, we propose Multi-Level Consistency and Conflict Decoupling (MLCCD), which captures conflicts at different levels from different layers of multimodal large language models (MLLMs). Specifically, we first use the MLLM's final decision representation to select visual and textual tokens relevant to the task, preventing irrelevant content from diluting sparse conflicts. Then, we preserve tokens whose representations change sharply between adjacent layers, capturing the knowledge each layer adds. Finally, we decouple this knowledge into consistency and conflict evidence and aggregate each across layers with its own router, adapting to varying conflict levels. Experiments on three benchmarks show that MLCCD outperforms existing methods.
