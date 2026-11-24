---
title: "Benchmarking Foundation Models for Bone Scaffold Pore Detection: A Comparative Analysis of Few-Shot Performance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28113"
tags: ["骨支架", "孔检测", "基础模型基准"]
---

# Benchmarking Foundation Models for Bone Scaffold Pore Detection: A Comparative Analysis of Few-Shot Performance

构建专家标注骨支架SEM数据集，12-shot下比较SAM3与YOLOv26孔隙估计。

[阅读原文](https://arxiv.org/abs/2611.28113)

## 内容

arXiv:2611.28113v1 Announce Type: new
Abstract: Evaluating the mechanical properties of bone scaffolds conventionally requires destructive testing or costly Finite Element Analysis, while deep learning alternatives are constrained by the scarcity of labeled biomaterial imaging data. This study introduces the first expert-annotated, pixel-dense dataset of biopolymer bone-scaffold SEM images, spanning five magnification series, and uses it to benchmark two state-of-the-art pre-trained foundation models under a 12-shot fine-tuning regime. SAM3, an instance segmenter, and YOLOv26, a bounding-box detector, feed the predicted pore geometry to regression heads that estimate Young's modulus and compressive yield strength. Our central finding is that both models fail by pore density rather than magnification: YOLOv26's predicted pore counts saturate and porosity estimation collapses on the most crowded frames, whereas SAM3 over-fragments sparse pore fields and merges adjacent pores in dense ones, producing eight catastrophic failures against three for YOLOv26. Averaged across the 44-image evaluation set, YOLOv26 achieves lower porosity error (19.9% vs. 23.1% MAE), higher precision, and a higher F1 score, whereas SAM3 offers pixel-level instance segmentation that YOLOv26's bounding boxes cannot reproduce. We conclude that model selection should be driven by pore density rather than SEM magnification alone.
