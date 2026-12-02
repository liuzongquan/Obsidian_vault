---
title: "Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01472"
tags: ["异构图神经网络", "3D场景图", "可解释性"]
---

# Explaining Knowledge Utilization in Heterogeneous GNNs for 3D Semantic Scene Graphs

构建诊断框架量化知识增强异构GNN对知识图谱的利用，发现模型倾向走数据驱动视觉捷径。

[阅读原文](https://arxiv.org/abs/2612.01472)

## 内容

arXiv:2612.01472v1 Announce Type: cross
Abstract: 3D Semantic Scene Graphs (3DSSGs) are an essential representation for embodied AI, effectively modeling environments by combining geometry, semantics, and relational information. Such 3DSSGs can be inferred using specialized heterogeneous Graph Neural Networks (Heterogeneous GNNs (H-GNNs)) by integrating complex, multi-modal sensory observations, which are increasingly augmented with external knowledge graphs (KGs) to improve relational reasoning. However, the black-box nature of these models obscures their internal decision-making processes, making it difficult to determine whether predictions genuinely rely on the integrated semantic priors or merely exploit sensor-data-based correlations. To address this transparency gap, we introduce a diagnostic evaluation framework for the systematic quantification of knowledge utilization in knowledge-augmented H-GNNs. We adapt existing Explainable AI (XAI) methods for heterogeneous graph structures and propose specialized metrics to quantify topological enrichment and semantic concept alignment. Our evaluation reveals a disconnect: without explicit architectural constraints, baseline models largely bypass the semantic structures of the Knowledge Graph (KG) in favor of learned, data-driven visual shortcuts. When we introduce architectural gating constraints to enforce semantic alignment, concept-level utilization drastically increases. Crucially, however, this enforcement triggers a substantial drop in relationship prediction performance. For the architecture and knowledge graph examined here, our findings question how effectively the integrated semantics are utilized, and they demonstrate that XAI can serve not only as a post-hoc descriptive tool but as a structural diagnostic instrument for examining symbolic knowledge integration in deep networks.
