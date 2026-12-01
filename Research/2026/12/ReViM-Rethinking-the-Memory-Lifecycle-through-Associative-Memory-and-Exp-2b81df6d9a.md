---
title: "ReViM: Rethinking the Memory Lifecycle through Associative Memory and Experience Learning for Agentic Long Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38744"
tags: ["ReViM", "长视频理解", "记忆生命周期"]
---

# ReViM: Rethinking the Memory Lifecycle through Associative Memory and Experience Learning for Agentic Long Video Understanding

免训练框架串联记忆构建、精化与经验学习，配GPT-5在LVBench较直接推理提升14.3个百分点。

[阅读原文](https://arxiv.org/abs/2611.38744)

## 内容

arXiv:2611.38744v1 Announce Type: new
Abstract: Long video understanding requires reasoning over temporally dispersed evidence under the context constraints of multimodal large language models. However, prebuilt memories commit processing and abstraction before downstream needs are known, which can leave unused content and missing details. Question-centered agents can revisit relevant scenes yet repeat unproductive searches, obtain insufficient information, and leave acquired knowledge and retrieval adjustments confined to individual tasks. We introduce ReViM, a training-free framework connecting memory construction, refinement, and experience learning through a continuous memory lifecycle. Specifically, (i) associative episodic memory links observations through shared relation schemas while preserving occurrence-specific role bindings, enabling contextual retrieval through relative activation; (ii) retrieval refinement translates unmet information needs into focused acquisition requests using current feedback and applicable experience; and (iii) joint experience learning generalizes the goals, conditions, completion checks, and actions of executed adjustments together, preserving their shared arguments for reuse across videos. Newly acquired information enriches video memory, while acquisition outcomes provide feedback for experience learning without reference answers. Video knowledge thus accumulates across questions, and retrieval procedures transfer across videos. Experiments on four benchmarks demonstrate consistent improvements across three backbones. With GPT-5, ReViM outperforms the compared methods and improves accuracy over direct inference by 14.3 percentage points on LVBench and 12.0 points on LongVideoBench Long.
