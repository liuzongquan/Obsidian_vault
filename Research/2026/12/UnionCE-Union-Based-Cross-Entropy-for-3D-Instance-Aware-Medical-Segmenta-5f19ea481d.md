---
title: "UnionCE: Union-Based Cross-Entropy for 3D Instance-Aware Medical Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.30223"
tags: ["UnionCE", "医学分割", "实例感知损失"]
---

# UnionCE: Union-Based Cross-Entropy for 3D Instance-Aware Medical Segmentation

提出按真值与预测掩码并集连通分量施加尺寸归一化交叉熵的损失，在五个3D医学分割数据集上病灶F1提升4.8至8.6点。

[阅读原文](https://arxiv.org/abs/2609.30223)

## 内容

arXiv:2609.30223v2 Announce Type: replace
Abstract: Medical image segmentation often requires finding and segmenting multiple lesions of widely varying sizes. Each lesion can matter for diagnosis or treatment, yet standard semantic segmentation losses give large lesions more influence than small ones. Existing instance-aware losses address this imbalance by giving each ground-truth lesion its own loss term, but leave small false detections weakly supervised and tend to gain recall at the cost of precision. We introduce UnionCE, a novel loss that accounts for both ground-truth and predicted objects. UnionCE groups the union of ground-truth and predicted masks into connected components and applies size-normalized cross-entropy within their Voronoi regions. This gives missed lesions and isolated false detections their own supervision, while balancing contributions across object sizes. We evaluate UnionCE on five 3D medical segmentation datasets spanning MRI, CT, and PET/CT, using a strong U-Net baseline and a modern transformer architecture. Averaged across datasets and architectures, UnionCE improves lesion-wise F1 by 4.8 to 8.6 percentage points over standard and instance-aware losses and is competitive with nnDetection, a self-configuring detection pipeline. UnionCE adds less than 3% to training time and is compatible with existing segmentation pipelines, allowing it to benefit from the broad body of research on medical image segmentation.
