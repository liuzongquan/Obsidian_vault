---
title: "When Visually Rich Documents Meet Multi-Vector Retrieval for Region-level Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27542"
tags: ["MV-VisRAG", "区域级检索", "视觉RAG"]
---

# When Visually Rich Documents Meet Multi-Vector Retrieval for Region-level Retrieval-Augmented Generation

提出MV-VisRAG，用自适应区域化与多向量表示实现区域级检索增强生成，在五个基准上提升检索与生成并减少视觉token。

[阅读原文](https://arxiv.org/abs/2611.27542)

## 内容

arXiv:2611.27542v1 Announce Type: new
Abstract: Visually rich documents (VRDs) convey knowledge through textual, visual, and layout information that text-centric Retrieval-Augmented Generation (Text-RAG) struggles to fully exploit. Recent Vision-RAG approaches enable retrieval and generation directly from document images, retaining this multimodal information. However, earlier Vision-RAG methods commonly adopt coarse retrieval representations and full-page visual contexts, which can obscure local evidence and introduce substantial redundancy and computational overhead. To address these challenges, we propose MV-VisRAG, a region-level Vision-RAG framework that uses semantically complete regions for both document representation and visual augmentation. Specifically, MV-VisRAG first constructs these regions through a ContentAdaptive Regionalization module. It then encodes them into local region vectors and a page-level global vector using a VLM-based retriever trained through multimodal reconstruction pretraining and retrieval fine-tuning. With this compact multi-vector representation, MV-VisRAG performs late-interaction retrieval and estimates region contributions from the resulting matching scores. These contributions guide the selection of relevant regions, which are then rearranged into a compact visual context for generation. Experiments across five benchmarks demonstrate retrieval and generation gains over corresponding baselines, while region-level augmentation substantially reduces visual tokens and computational cost. Our code will be made publicly available at https://github.com/xandery-geek/MV-VisRAG.
