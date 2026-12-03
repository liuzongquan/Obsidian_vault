---
title: "FusionBERT: Multi-View Image--3D Retrieval via Attentive Visual Fusion and Normal-Aware 3D Encoder"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.02583"
tags: ["FusionBERT", "图像-3D检索", "多视图融合"]
---

# FusionBERT: Multi-View Image--3D Retrieval via Attentive Visual Fusion and Normal-Aware 3D Encoder

提出FusionBERT多视图图像-3D检索框架，用注意力聚合多视图特征和法线感知3D编码器，在合成3D模型检索上优于SOTA多模态大模型。

[阅读原文](https://arxiv.org/abs/2604.02583)

## 内容

arXiv:2604.02583v4 Announce Type: replace
Abstract: We propose FusionBERT, a novel multi-view visual fusion framework for image--3D multimodal retrieval. Existing image--3D representation learning methods predominantly focus on feature alignment of a single object image and its 3D model, limiting their applicability in realistic scenarios where an object is typically observed and captured from multiple viewpoints. Although multi-view observations naturally provide complementary geometric and appearance cues, existing multimodal large models rarely explore how to effectively fuse such multi-view visual information for better cross-modal retrieval. To address this limitation, we introduce a multi-view image--3D retrieval framework named FusionBERT, which innovatively utilizes an attention-based multi-view visual aggregator to adaptively integrate features from multi-view images of an object. The proposed multi-view visual encoder fuses inter-view complementary relationships and selectively emphasizes informative visual cues across multiple views to get a more robustly fused visual feature for better 3D model matching. Furthermore, FusionBERT proposes a normal-aware 3D model encoder that can further enhance the 3D geometric feature of an object model by jointly encoding point normals and 3D positions, enabling a more robust representation learning for textureless or color-degraded 3D models. Extensive image--3D retrieval experiments on synthetic 3D models demonstrate that FusionBERT achieves significantly higher retrieval accuracy than SOTA multimodal large models under both single-view and multi-view settings, establishing a strong baseline for multi-view multimodal retrieval.
