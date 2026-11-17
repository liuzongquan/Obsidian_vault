---
title: "Breaking the Visual Shortcuts in Multimodal Knowledge-Based Visual Question Answering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.22843"
tags: ["RETINA", "MIMIR", "知识型VQA"]
---

# Breaking the Visual Shortcuts in Multimodal Knowledge-Based Visual Question Answering

构建去除视觉捷径的RETINA基准并提多图多模态检索器MIMIR，实验显示现有模型在去捷径后性能显著下降。

[阅读原文](https://arxiv.org/abs/2511.22843)

## 内容

arXiv:2511.22843v3 Announce Type: replace
Abstract: Existing Multimodal Knowledge-Based Visual Question Answering (MKB-VQA) benchmarks suffer from "visual shortcuts", as the query image typically matches the primary subject entity of the target document. We demonstrate that models can exploit these shortcuts, achieving comparable results using visual cues alone. To address this, we introduce Relational Entity Text-Image kNowledge Augmented (RETINA) benchmark, automatically constructed using an LLM-driven pipeline, consisting of 120k training and 2k human-curated test set. RETINA contains queries referencing secondary subjects (i.e. related entities) and pairs them with images of these related entities, removing the visual shortcut. When evaluated on RETINA existing models show significantly degraded performance, confirming their reliance on the shortcut. Furthermore, we propose Multi-Image MultImodal Retriever (MIMIR), which enriches document embeddings by augmenting images of multiple related entities, effectively handling RETINA, unlike prior work that uses only a single image per document. Our experiments validate the limitations of existing benchmarks and demonstrate the effectiveness of RETINA and MIMIR. Our project is available at: Project Page.
