---
title: "Align Your Query: Representation Alignment for Multimodality Medical Object Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.02789"
tags: ["医学检测", "模态对齐", "QueryREPA"]
---

# Align Your Query: Representation Alignment for Multimodality Medical Object Detection

用模态token与对比式查询对齐让DETR类检测器共享表示，多模态混合训练下AP稳定提升且几乎无额外延迟。

[阅读原文](https://arxiv.org/abs/2510.02789)

## 内容

arXiv:2510.02789v3 Announce Type: replace-cross
Abstract: Medical object detection suffers when a single detector is trained on mixed medical modalities (e.g., CXR, CT, MRI) due to heterogeneous statistics and disjoint representation spaces. To address this challenge, we turn to representation alignment, an approach that has proven effective for bringing features from different sources into a shared space. Specifically, we target the representations of DETR-style object queries and propose a simple, detector-agnostic framework to align them with modality context. First, we define modality tokens: compact, text-derived embeddings encoding imaging modality that are lightweight and require no extra annotations. We integrate the modality tokens into the detection process via Multimodality Context Attention (MoCA), mixing object-query representations via self-attention to propagate modality context within the query set. This preserves DETR-style architectures and adds negligible latency while injecting modality cues into object queries. We further introduce QueryREPA, a short pretraining stage that aligns query representations to their modality tokens using a task-specific contrastive objective with modality-balanced batches. Together, MoCA and QueryREPA produce modality-aware, class-faithful queries that transfer effectively to downstream training. Across diverse modalities trained altogether, the proposed approach consistently improves AP with minimal overhead and no architectural modifications, offering a practical path toward robust multimodality medical object detection.
