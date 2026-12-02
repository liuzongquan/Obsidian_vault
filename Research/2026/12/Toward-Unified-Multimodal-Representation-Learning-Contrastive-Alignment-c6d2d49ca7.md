---
title: "Toward Unified Multimodal Representation Learning: Contrastive Alignment of Text, Image, and Point Cloud"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.07874"
tags: ["CTP", "多模态对齐", "点云"]
---

# Toward Unified Multimodal Representation Learning: Contrastive Alignment of Text, Image, and Point Cloud

将成对相似度矩阵扩展为文本-图像-点云三模态相似张量并掩蔽部分匹配负样本，零样本分类与检索均超成对基线。

[阅读原文](https://arxiv.org/abs/2603.07874)

## 内容

arXiv:2603.07874v2 Announce Type: replace
Abstract: Contrastive Language-Image Pre-training (CLIP) has shown impressive performance in aligning visual and textual representations. Recent works have extended this paradigm to 3D vision, where a common strategy is to align point-cloud representations with text and image features through pairwise contrastive objectives. However, such pairwise formulations optimize modality pairs separately rather than multimodal tuples jointly. In this paper, we propose Contrastive Tensor Pre-training (CTP), a joint contrastive learning framework that extends the pairwise similarity matrix to a multimodal similarity tensor for text--image--point-cloud alignment. We further study two key aspects of joint multimodal learning. First, we show that a simple geometric scorer can effectively align the three modality representations. Second, we identify partial-match negatives introduced by joint tuple construction and show that masking them improves joint alignment. Experiments on real-world automotive LiDAR from nuScenes and dense point clouds from ULIP-ShapeNet show that CTP outperforms a matched pairwise baseline in both zero-shot classification and instance-level retrieval. The learned representations also transfer to KITTI and Waymo without target-domain training, further supporting the cross-dataset generalization of CTP.
