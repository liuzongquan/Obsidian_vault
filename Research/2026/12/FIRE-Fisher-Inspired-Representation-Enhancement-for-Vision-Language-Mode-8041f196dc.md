---
title: "FIRE: Fisher-Inspired Representation Enhancement for Vision-Language Model Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04957"
tags: ["CLIP适配", "Fisher分析", "FIRE"]
---

# FIRE: Fisher-Inspired Representation Enhancement for Vision-Language Model Adaptation

FIRE从Fisher视角分析视觉与文本通路优化不对称，用冻结多模态记忆与4D调制向量实现基类到新类识别。

[阅读原文](https://arxiv.org/abs/2612.04957)

## 内容

arXiv:2612.04957v1 Announce Type: new
Abstract: Adapting CLIP to downstream tasks requires incorporating task-specific knowledge while preserving its generalization to novel classes and distribution shifts. However, existing methods largely overlook the relative optimization behavior of the visual and textual pathways. From an empirical Fisher perspective, we observe that global textual injection is often associated with substantial pathway-wise optimization asymmetry, reflected by markedly different parameter-normalized gradient sensitivities between the visual and textual pathways. Based on this observation, we propose Fisher Inspired Representation Enhancement (FIRE), which constructs a frozen, non-parametric multimodal memory from LLM-generated class descriptions and labeled visual prototypes. A hierarchical retrieval mechanism selects input-relevant semantic evidence, while a consistency-aware bounded calibration module regulates its contribution and retains the original CLIP prediction as an anchor. FIRE keeps the external descriptions, memory entries, and retrieval structure frozen, and optimizes only four D-dimensional channel-wise modulation vectors, totaling 4D scalar parameters. Extensive experiments demonstrate that FIRE substantially reduces modal asymmetry while achieving strong base-to-novel recognition and robust generalization under distribution shifts.
