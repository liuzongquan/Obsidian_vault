---
title: "When More Metadata Misleads: Probing Field-Level Grounding in LLM-Generated Museum Descriptions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31193"
tags: ["博物馆描述", "元数据接地", "字段级评估"]
---

# When More Metadata Misleads: Probing Field-Level Grounding in LLM-Generated Museum Descriptions

论文用受控字段探针研究博物馆藏品描述生成，发现字段类型决定模型接地或臆测。

[阅读原文](https://arxiv.org/abs/2610.31193)

## 内容

arXiv:2610.31193v1 Announce Type: new
Abstract: Metadata-conditioned generation is often framed as a data-to-text task in which additional input fields should improve grounding. Museum description generation challenges this assumption because catalogue records are heterogeneous, partially visual, and unevenly documented across geographic regions. We study how metadata composition shapes the generation of artefact descriptions through a two-phase framework. Phase 1 analyses natural metadata variation in a large museum collection, where field count, field type, image availability, and Place co-vary. Phase 2 introduces controlled field probes that hold object identity fixed while varying metadata quantity, field type, and image access. Our results show that metadata quantity alone does not explain generation behaviour. Field type determines whether models ground, omit, or infer information, while images can both support visual grounding and increase unsupported interpretation. More broadly, our findings show that metadata-conditioned data-to-text evaluation should assess field- and claim-level support, rather than relying only on aggregate input coverage or reference similarity.
