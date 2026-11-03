---
title: "SE-Mem: Semantic-Episodic Memory for Scene-Consistent Generative View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00658"
tags: ["SE-Mem", "生成式视角合成", "语义记忆"]
---

# SE-Mem: Semantic-Episodic Memory for Scene-Consistent Generative View Synthesis

论文受语义与情景记忆启发提出SE-Mem框架，用结构化3D记忆与两阶段检索提升新视角合成场景一致性。

[阅读原文](https://arxiv.org/abs/2611.00658)

## 内容

arXiv:2611.00658v1 Announce Type: new
Abstract: Generative view synthesis aims to synthesize novel-view videos from reference observations along user-defined camera trajectories. Maintaining global scene consistency throughout this process remains challenging for camera-conditioned interactive video generators. Existing approaches typically select reference frames based solely on camera poses, overlooking whether the content remains semantically relevant or even visible. To address these limitations, we draw inspiration from semantic and episodic memory in human cognition, in which semantic memory captures generalized knowledge across experiences, whereas episodic memory preserves information tied to specific past events and contexts. Motivated by the complementary roles of semantic and episodic memory, we introduce SE-Mem, a Semantic-Episodic Memory framework that organizes historical observations in a structured 3D representation and augments its elements with semantic importance scores. A two-stage memory retrieval strategy is designed to identify the most informative frames to provide contextual guidance. Taking into account both semantic significance and geometric visibility, SE-Mem preserves semantic coherence and fine-grained visual details during novel view synthesis. Extensive evaluations show that our approach improves visual quality and achieves competitive geometric consistency across multiple benchmarks.
