---
title: "FAIRP: Fidelity-Aware Image-Only Retrieval Poisoning in Multimodal RAG"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39866"
tags: ["FAIRP", "多模态RAG", "检索投毒"]
---

# FAIRP: Fidelity-Aware Image-Only Retrieval Poisoning in Multimodal RAG

提出FAIRP仅优化图像像素扰动实施多模态RAG检索投毒，在InfoSeek上固定查询和类共享攻击平均成功率77.6%和51.6%。

[阅读原文](https://arxiv.org/abs/2611.39866)

## 内容

arXiv:2611.39866v1 Announce Type: new
Abstract: Existing knowledge base (KB) poisoning attacks on multimodal retrieval-augmented generation (RAG) typically rely on attacker-crafted misleading text or images designed around predefined outputs. We propose FAIRP (Fidelity-Aware Image-only Retrieval Poisoning), an image-only poisoning framework that manipulates retrieval without controlling paired text, specifying target answers, or using gradients from the downstream vision-language model (VLM). Starting from images unrelated to the query, the attacker optimizes pixel perturbations to improve their retrieval rankings; after submission, the KB automatically generates paired text through the normal ingestion process. The resulting image-text records compete with existing records for retrieval, alter evidence selection, and turn correct Clean-RAG answers into incorrect ones, while the original KB records and all model parameters remain unchanged. We evaluate our method on InfoSeek using three retrievers under three retrieval configurations and four VLMs, achieving average ASRs of 77.6% and 51.6% for fixed-query and category-shared attacks, respectively. Experiments with two models, each serving as both the retriever and captioner, demonstrate that our attack can manipulate retrieval while preserving caption fidelity, revealing differences in task-specific visual feature utilization. Further analyses examine attack effectiveness through question reformulation, transferability, and ablation studies.
