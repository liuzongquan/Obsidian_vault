---
title: "Heading Hierarchy Reconstruction for Complex and Long Documents with Level-Wise Multimodal Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18238"
tags: ["标题层级重建", "VLM", "多模态记忆"]
---

# Heading Hierarchy Reconstruction for Complex and Long Documents with Level-Wise Multimodal Memory

提出基于VLM的逐层多模态记忆框架增量重建长文档标题层级，并发布含250篇文档、11212页的CLDoc-HHRBench。

[阅读原文](https://arxiv.org/abs/2610.18238)

## 内容

arXiv:2610.18238v1 Announce Type: cross
Abstract: Vision-language models (VLMs) have been widely adopted for document parsing and optical character recognition (OCR), as they can accurately extract page-level elements. However, downstream applications such as retrieval-augmented generation (RAG) also require coherent document-level structure. Although these models indicate heading levels using different numbers of preceding ``\#'' symbols, page-by-page prediction often lacks document-level consistency. In practice, input-resolution and context-length constraints make it infeasible for a VLM to jointly process all page images in documents containing tens or hundreds of pages. To address this limitation, we propose a VLM-based framework that incrementally reconstructs heading hierarchies with a \emph{level-wise multimodal memory}. The memory retains a compact subset of all previously processed pages, selected by anchors. Our framework supports flexible anchor selection, and in this work we select the most recent node at each level, allowing the VLM to observe the visual, textual, and layout patterns of headings at every level. For comprehensive evaluation, we also introduce the Complex and Long Document Heading Hierarchy Reconstruction Benchmark (CLDoc-HHRBench), comprising 250 documents and 11,212 pages with expert-verified annotations. Experiments on CLDoc-HHRBench and three existing benchmarks demonstrate the effectiveness of our method.
