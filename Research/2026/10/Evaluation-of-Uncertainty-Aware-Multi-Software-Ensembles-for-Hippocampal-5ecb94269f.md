---
title: "Evaluation of Uncertainty-Aware Multi-Software Ensembles for Hippocampal Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31505"
tags: ["海马体分割", "不确定性", "集成"]
---

# Evaluation of Uncertainty-Aware Multi-Software Ensembles for Hippocampal Segmentation

比较5种海马体分割方法的集成，用方差与熵标记低置信案例。

[阅读原文](https://arxiv.org/abs/2610.31505)

## 内容

arXiv:2610.31505v1 Announce Type: new
Abstract: Accurate hippocampal segmentation can be a useful tool for diagnosing and monitoring neurological conditions such as Alzheimer's disease and epilepsy. While numerous automated segmentation methods exist, their clinical adoption remains limited. Reliable uncertainty assessment can enhance trust and facilitate clinical translation. This study evaluates ensembles of five heterogeneous hippocampal segmentation methods - InnerEye, ASHS, FastSurfer, HippoSeg, and FreeSurfer - across two dementia datasets and one epilepsy dataset. The sub-ensemble containing InnerEye, FastSurfer, and HippoSeg emerged as both accurate and efficient, highlighting the feasibility of balancing computational cost and performance. Additionally, ensemble-derived uncertainty quantification with sample variance, mutual information, and predictive entropy is shown to reduce inaccurate segmentations by flagging low-confidence cases, potentially providing a mechanism for automatically escalating ambiguous cases for expert assessment. Lastly, this study explores the downstream clinical utility of ensemble-derived uncertainty, finding a significant correlation with motion artefact severity and a modest contribution to Alzheimer's disease classification.
