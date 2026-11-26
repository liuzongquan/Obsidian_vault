---
title: "One Representation to Rule Them All -- Open-Vocabulary Change Detection from Text or Visual Examples"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34430"
tags: ["变化检测", "开放词表", "DINOv3"]
---

# One Representation to Rule Them All -- Open-Vocabulary Change Detection from Text or Visual Examples

提出免训练OVTSID3，统一DINOv3表示空间支持文本或视觉示例驱动的开放词表变化检测。

[阅读原文](https://arxiv.org/abs/2611.34430)

## 内容

arXiv:2611.34430v1 Announce Type: cross
Abstract: Open-vocabulary change detection (OVCD) aims to localise user-specified changes without retraining for predefined categories. Existing approaches typically rely on textual descriptions and combine separate models for region proposal, semantic recognition, and temporal comparison. This limits how target concepts can be expressed and makes detection dependent on several intermediate predictions. We introduce OVTSID3, a training-free framework that unifies region grouping, concept identification, and temporal comparison in the representation space of DINOv3. OVTSID3 supports two complementary modes of concept specification: zero-shot textual queries or one-shot visual prompting through a masked reference pair. OVTSID3 outperforms all prior training-free OVCD methods on two building and two natural-disaster benchmarks, raising the average F1 by 8.9 points. OVTSID3 also supports semantic change detection and achieves state-of-the-art on SECOND. These results demonstrate the flexibility of a unified representation for text- or example-guided change detection without task-specific model training.
