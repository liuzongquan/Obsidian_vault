---
title: "UniMoFlow: Grounding Instruction-Driven 3D Human Motion Editing in Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.09143"
tags: ["UniMoFlow", "动作编辑", "Omni-MoEdit"]
---

# UniMoFlow: Grounding Instruction-Driven 3D Human Motion Editing in Generation

提出UniMoFlow与SAFE推理策略，并用闭环合成管线构建大规模指令驱动3D人体动作编辑数据集。

[阅读原文](https://arxiv.org/abs/2608.09143)

## 内容

arXiv:2608.09143v2 Announce Type: replace
Abstract: Instruction-driven editing of 3D human motion requires precise spatiotemporal localization, rich semantic grounding, and strict preservation of unmodified content. Existing methods either resort to training-free adaptation of generative models or rely solely on triplet supervision; however, adaptation often yields suboptimal control, and manually curated triplet datasets remain severely limited in scale and semantic diversity. To overcome this bottleneck, we ground motion editing directly within text-to-motion generation across data, architecture, and inference. At the data level, we develop a closed-loop synthesis-and-verification pipeline that produces Omni-MoEdit, a large-scale dataset spanning body-part, amplitude, temporal, action, and style edits. At the architectural level, we introduce UniMoFlow, a unified latent flow-matching model that shares broad semantic and kinematic knowledge between generation and editing. At the inference level, SAFE (Source-Anchored Flow Editing) complements UniMoFlow with controllable, source-anchored refinement. Furthermore, we augment standard evaluations with semantics-aware metrics to account for valid edits that inherently deviate from a single ground-truth reference. Extensive experiments demonstrate improved target-text alignment, edit effectiveness, and cycle consistency, while maintaining competitive source fidelity and text-to-motion generation quality.
