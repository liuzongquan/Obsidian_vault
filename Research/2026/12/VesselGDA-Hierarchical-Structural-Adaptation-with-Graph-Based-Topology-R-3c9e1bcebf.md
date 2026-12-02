---
title: "VesselGDA: Hierarchical Structural Adaptation with Graph-Based Topology Reasoning for Source-Free Cross-Domain Vessel Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02073"
tags: ["VesselGDA", "血管分割", "无源域适应"]
---

# VesselGDA: Hierarchical Structural Adaptation with Graph-Based Topology Reasoning for Source-Free Cross-Domain Vessel Segmentation

提出分层结构感知框架VesselGDA，用图拓扑推理提升无源跨域血管分割的细支恢复。

[阅读原文](https://arxiv.org/abs/2612.02073)

## 内容

arXiv:2612.02073v1 Announce Type: new
Abstract: Accurate vessel segmentation is clinically important but particularly challenging because vascular structures are sparse, hierarchically organized, and topologically connected, requiring preservation of vessel continuity and branch connectivity. Meanwhile, densely annotated target-domain data are often unavailable in clinical applications, motivating source-free adaptation. However, existing approaches are largely designed for generic segmentation and mainly focus on appearance, feature, or pixel-wise adaptation, with limited ability to preserve vessel-specific hierarchical and topological structures under domain shift. We propose VesselGDA, a hierarchical structure-aware framework for source-free cross-domain vessel segmentation under both Source-Free Unsupervised Domain Adaptation (SFUDA) and strict single-case test-time adaptation (TTA), where uncertainty-aware dense adaptation stabilizes reliable major vessels, while the key Relational Topology Reasoning module constructs a target-specific vessel graph and employs a GNN teacher to reason over connectivity among uncertain vessel candidates, enabling recovery of thin and fragmented branches that are difficult to resolve through pixel-wise adaptation alone; the topology-aware predictions are then distilled into the dense segmentation network for efficient inference. We evaluate VesselGDA across challenging 2D and 3D adaptation scenarios, including Fundus-to-DSA and TOF-MRA-to-SNAP-MRA adaptation, with additional Fundus-to-Fundus experiments. Under both target-set SFUDA and strict single-case TTA, VesselGDA consistently outperforms representative adaptation methods, demonstrating the effectiveness of its hierarchical structural design across different source-free deployment settings. Ablation analyses further validate the complementary roles within this hierarchy.
