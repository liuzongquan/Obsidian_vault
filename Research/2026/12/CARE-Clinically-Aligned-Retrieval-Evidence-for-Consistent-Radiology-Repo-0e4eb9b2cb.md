---
title: "CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05878"
tags: ["CARE", "放射报告生成", "检索增强"]
---

# CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation

提出CARE时序一致检索监督与疾病感知对齐，提升放射报告生成并减少重复模板。

[阅读原文](https://arxiv.org/abs/2612.05878)

## 内容

arXiv:2612.05878v1 Announce Type: new
Abstract: Automatic radiology report generation has the potential to assist radiologists by providing preliminary clinical descriptions. Despite recent progress in medical vision-language models, generated reports often contain factual inconsistencies and repetitive templated findings, indicating weak grounding to image evidence. Retrieval-augmented generation (RAG) improves grounding by conditioning on prior reports; however, existing end-to-end optimization suffers from representation inconsistency, as actively updated query representations diverge from stale historical keys. This mismatch destabilizes the retrieval space and disrupts supervision. We propose CARE (Clinically Aligned Retrieval Evidence), a multimodal framework introducing temporally coherent retrieval supervision. CARE maintains a shared memory queue populated by a slowly evolving momentum key encoder to ensure a stable representation space. We further introduce a disease-aware alignment objective that enforces diagnostic agreement between input images and retrieved reports to guide generation. Trained on IU-Xray and evaluated on the unseen MIMIC-CXR-RRG dataset, CARE significantly improves report quality. It nearly doubles clinical entity extraction performance in training-free adaptation settings and substantially reduces repetitive report collapse across multiple backbones. The source code is available at: https://github.com/Levii-zhu/CARE
