---
title: "When More Metadata Misleads: Probing Field-Level Grounding in LLM-Generated Museum Descriptions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31193"
tags: ["元数据", "博物馆描述", "接地性"]
---

# When More Metadata Misleads: Probing Field-Level Grounding in LLM-Generated Museum Descriptions

通过受控字段探针发现元数据数量本身不决定生成行为，字段类型与图像可得性才决定模型是接地、省略还是臆测。

[阅读原文](https://arxiv.org/abs/2610.31193)

## 内容

arXiv:2610.31193v1 Announce Type: cross
Abstract: Metadata-conditioned generation is often framed as a data-to-text task in which additional input fields should improve grounding. Museum description generation challenges this assumption because catalogue records are heterogeneous, partially visual, and unevenly documented across geographic regions. We study how metadata composition shapes the generation of artefact descriptions through a two-phase framework. Phase 1 analyses natural metadata variation in a large museum collection, where field count, field type, image availability, and Place co-vary. Phase 2 introduces controlled field probes that hold object identity fixed while varying metadata quantity, field type, and image access. Our results show that metadata quantity alone does not explain generation behaviour. Field type determines whether models ground, omit, or infer information, while images can both support visual grounding and increase unsupported interpretation. More broadly, our findings show that metadata-conditioned data-to-text evaluation should assess field- and claim-level support, rather than relying only on aggregate input coverage or reference similarity.
