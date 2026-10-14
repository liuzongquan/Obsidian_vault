---
title: "Exploring Motion-Language Alignment for Text-driven Motion Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.02973"
tags: ["MLA-Gen", "文本驱动动作", "注意力汇聚"]
---

# Exploring Motion-Language Alignment for Text-driven Motion Generation

提出MLA-Gen并结合SinkRatio与对齐感知掩码，改善文本到人体动作的语义对齐。

[阅读原文](https://arxiv.org/abs/2604.02973)

## 内容

arXiv:2604.02973v2 Announce Type: replace
Abstract: Text-driven human motion generation aims to synthesize realistic motion sequences that follow textual descriptions. Despite recent advances, accurately aligning motion dynamics with textual semantics remains a fundamental challenge. In this paper, we revisit text-to-motion generation from the perspective of motion-language alignment and propose MLA-Gen, a framework that integrates global motion priors with fine-grained local conditioning. This design enables the model to capture common motion patterns, while establishing detailed alignment between texts and motions. Furthermore, we identify a previously overlooked attention sink phenomenon in human motion generation, where attention disproportionately concentrates on the start text token, limiting the utilization of informative textual cues and leading to degraded semantic grounding. To analyze this issue, we introduce SinkRatio, a metric for measuring attention concentration, and develop alignment-aware masking and control strategies to regulate attention during generation. Extensive experiments demonstrate that our approach consistently improves both motion quality and motion-language alignment over strong baselines.
