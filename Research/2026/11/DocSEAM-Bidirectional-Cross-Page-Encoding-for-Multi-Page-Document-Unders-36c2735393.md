---
title: "DocSEAM: Bidirectional Cross-Page Encoding for Multi-Page Document Understanding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34420"
tags: ["DocSEAM", "多页文档", "跨页编码"]
---

# DocSEAM: Bidirectional Cross-Page Encoding for Multi-Page Document Understanding

提出DocSEAM模块，在视觉编码器与语言模型间用中心锚定掩码注意力融合相邻页信息，10B以下开源模型多页文档VQA达SOTA。

[阅读原文](https://arxiv.org/abs/2611.34420)

## 内容

arXiv:2611.34420v1 Announce Type: cross
Abstract: Multi-page document vision-language models encode each page independently, creating a feature-level discontinuity at page boundaries: visual tokens are formed without access to content on adjacent pages, and the language model must reason over these page representations formed in isolation. We introduce DocSEAM (Document Selective Enrichment via Anchored Masking), a lightweight module inserted between a pretrained vision encoder and the language model that injects the inductive bias of local cross-page context into visual representations. For each page, DocSEAM forms a local triplet with its two neighbors, applies center-anchored masked self-attention with directional salience gates to fuse information from neighbor pages, and returns only the enriched center-page tokens, leaving the visual token count unchanged. After a supervised cross-page warm-up and multi-page fine-tuning with DocSEAM frozen, our 9B-parameter model achieves state-of-the-art results among the evaluated open-weight models of up to 10B parameters on five multi-page document VQA benchmarks. We further show that under controlled re-pagination, DocSEAM reduces sensitivity to boundary placement and improves cross-page span localization
