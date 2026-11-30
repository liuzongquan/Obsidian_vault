---
title: "GrapHist: Graph Self-Supervision for Histopathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.00143"
tags: ["GrapHist", "图自监督", "病理"]
---

# GrapHist: Graph Self-Supervision for Histopathology

提出以细胞图为中心的图自监督框架GrapHist，预训练1100万个细胞图，同等数据下优于DINOv2与MAE基线。

[阅读原文](https://arxiv.org/abs/2603.00143)

## 内容

arXiv:2603.00143v2 Announce Type: replace
Abstract: Self-supervised vision models have achieved strong performance in digital pathology, but their representations are learned from regular image grids without explicitly encoding the cellular organization that structures histopathological tissue. We investigate whether representing tissues directly as cell graphs can provide a more data- and compute-efficient inductive bias for histopathology representation learning. We introduce GrapHist, a graph-based self-supervised learning framework that combines masked graph autoencoding with adaptive message passing to learn transferable cell-centric representations. To examine how much biological context to retain in this representation, we consider two configurations: GrapHist-S, which models cellular morphology and spatial organization, and GrapHist-E, which additionally incorporates descriptors of tissue context between neighboring cells. We pre-train both variants on a large collection of 11 million cell graphs derived from breast tissues and evaluate across cell-, region-, and slide-level benchmarks, including external-cohort and cross-tissue transfer. Under matched source data and training exposure, GrapHist-S consistently outperforms DINOv2- and MAE-based vision baselines across the evaluated downstream tasks while using substantially fewer parameters and less pre-training time. GrapHist-E provides additional, task-dependent gains, indicating that intercellular context can complement cellular morphology and topology in selected settings. Finally, we release the processed graph representations of five public digital pathology datasets, together with our code (https://github.com/ogutsevda/graphist/), to facilitate reproducible evaluation of graph methods in computational pathology.
