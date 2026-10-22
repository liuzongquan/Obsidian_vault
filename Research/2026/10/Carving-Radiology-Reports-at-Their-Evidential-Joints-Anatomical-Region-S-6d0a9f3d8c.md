---
title: "Carving Radiology Reports at Their Evidential Joints: Anatomical Region Sets as Generation Units"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29165"
tags: ["RadCarve", "放射报告", "解剖区域"]
---

# Carving Radiology Reports at Their Evidential Joints: Anatomical Region Sets as Generation Units

提出RadCarve以解剖区域集合为生成单元，联合选择视觉证据，提升放射报告生成与绑定指标。

[阅读原文](https://arxiv.org/abs/2610.29165)

## 内容

arXiv:2610.29165v1 Announce Type: new
Abstract: Organizing radiology reports into independently generated units offers a way to generate fine-grained clinical content and bind it to visual evidence. However, existing methods typically adopt generation-unit structures not directly specified in natural reports or their annotations, introducing additional modeling compromises. We propose RadCarve, which instead defines generation units directly from the anatomical region sets in existing statement-region correspondences, unifying unit formation with visual evidence selection. RadCarve's planner uses composition-specialized query banks to jointly predict unit existence and region composition from the image, iteratively refining both with regional evidence aggregated according to current membership predictions. The generator independently produces each unit's text conditioned on the joint visual evidence of its predicted region set. Compared with strong baselines, RadCarve improves CXRFEScore by 9.4% in unit generation given region sets and achieves 2.4 times the end-to-end binding F1. It also achieves leading report-generation results on Chest ImaGenome and PadChest-GR, using fewer than one-sixth as many parameters as large-scale baselines.
