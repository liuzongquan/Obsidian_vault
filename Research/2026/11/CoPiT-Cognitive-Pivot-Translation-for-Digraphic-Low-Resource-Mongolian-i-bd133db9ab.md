---
title: "CoPiT: Cognitive Pivot Translation for Digraphic Low-Resource Mongolian in the Traditional Script"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.05849"
tags: ["CoPiT", "蒙古文翻译", "低资源"]
---

# CoPiT: Cognitive Pivot Translation for Digraphic Low-Resource Mongolian in the Traditional Script

提出CoPiT认知枢轴翻译，经西里尔蒙古文中转，传统蒙古文COMET最高提升1.6倍。

[阅读原文](https://arxiv.org/abs/2607.05849)

## 内容

arXiv:2607.05849v2 Announce Type: replace
Abstract: Low-resource languages remain challenging for machine translation, and Mongolian is a representative case. As a digraphic language, Mongolian is written in both Cyrillic and Traditional scripts, which exhibit a severe imbalance in data availability. While the Cyrillic script is relatively well-resourced, the Traditional script remains extremely data-scarce and orthographically ambiguous, leading to substantial performance degradation in direct translation. We propose CoPiT, a cognitively motivated pivot-based translation pipeline that exploits this internal resource hierarchy by routing translation through the Cyrillic script. The pipeline explicitly resolves script-induced ambiguity in the Traditional script before translation, enabling more stable and accurate meaning transfer. Across multiple backbone models and target languages, CoPiT generally improves over direct translation, with substantial absolute BLEU improvements and up to 1.5-1.6x gains in COMET. These gains allow strong open-source models to match or outperform GPT-4.1 under comparable evaluation settings. Beyond inference-time improvements, CoPiT enables the construction of synthetic parallel data directly from Traditional-script text, mitigating data scarcity in realistic low-resource scenarios. We release a new multi-script parallel dataset covering Mongolian in both scripts alongside English, Korean, and Russian.
