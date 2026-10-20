---
title: "Stride Independent Patching for Deep Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12216"
tags: ["SSP切块", "语义分割", "训练效率"]
---

# Stride Independent Patching for Deep Learning

提出半自动步长无关切块SSP，与重叠/非重叠切块在DeepLabV3+三种主干上对比，SSP普遍分割得分更高且训练时间最短。

[阅读原文](https://arxiv.org/abs/2610.12216)

## 内容

arXiv:2610.12216v2 Announce Type: replace
Abstract: This paper presents semi-automatic stride-independent patching (SSP) as an alternative to automatic stride-dependent patching techniques. SSP uses user or expert input to position predefined patches over one or more objects of interest. To evaluate its effectiveness, three patch-based datasets were created using SSP, overlapping patching (Overlap), and non-overlapping patching (Noverlap). DeepLabV3+ models with ResNet50, ResNet18, and MobileNetV2 backbones were trained sepa-rately on each dataset. Quantitative evaluations were performed on the respective test splits and a common external test set. SSP generally achieved higher segmentation scores on the test splits and required the shortest model training time across all three backbones. On the external test set, SSP achieved the highest average precision and F1-score across backbones, whereas Noverlap achieved the highest average recall. These preliminary results demonstrate that the potentially greater spatial coverage of Noverlap and Overlap did not generally translate into better segmentation perfor-mance and that SSP offers a favorable balance between segmentation performance and model training time.
