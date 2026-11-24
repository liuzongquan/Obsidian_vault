---
title: "RQFormer: Rotated Query Transformer for End-to-End Oriented Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2311.17629"
tags: ["RQFormer", "旋转目标检测", "RRoI注意力"]
---

# RQFormer: Rotated Query Transformer for End-to-End Oriented Object Detection

提出旋转查询Transformer，用RRoI注意力对齐位置查询与键、SDQ筛选差异化查询，改进端到端旋转目标检测。

[阅读原文](https://arxiv.org/abs/2311.17629)

## 内容

arXiv:2311.17629v5 Announce Type: replace
Abstract: Oriented object detection presents a challenging task due to the presence of object instances with multiple orientations, varying scales, and dense distributions. Recently, end-to-end detectors have made significant strides by employing attention mechanisms and refining a fixed number of queries through consecutive decoder layers. However, existing end-to-end oriented object detectors still face two primary challenges: 1) misalignment between positional queries and keys, leading to inconsistency between classification and localization; and 2) the presence of a large number of similar queries, which complicates one-to-one label assignments and optimization. To address these limitations, we propose an end-to-end oriented detector called the Rotated Query Transformer, which integrates two key technologies: Rotated RoI Attention (RRoI Attention) and Selective Distinct Queries (SDQ). First, RRoI Attention aligns positional queries and keys from oriented regions of interest through cross-attention. Second, SDQ collects queries from intermediate decoder layers and filters out similar ones to generate distinct queries, thereby facilitating the optimization of one-to-one label assignments. Finally, extensive experiments conducted on four remote sensing datasets and one scene text dataset demonstrate the effectiveness of our method. To further validate its generalization capability, we also extend our approach to horizontal object detection The code is available at https://github.com/wokaikaixinxin/RQFormer
