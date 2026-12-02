---
title: "CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01347"
tags: ["CoG-Bio", "超声测量", "DINOv3"]
---

# CoG-Bio:Adapting Vision Foundation Models for Structured Ultrasound Biometry

提出CoG-Bio，将冻结DINOv3编码器适配为九个超声生物测量任务的多任务系统，用一致性加权与几何校正降低径向误差。

[阅读原文](https://arxiv.org/abs/2612.01347)

## 内容

arXiv:2612.01347v1 Announce Type: new
Abstract: Accurate ultrasound biometry underpins fetal growth assessment and cardiac measurement. It requires landmarks that are localized precisely. These landmarks must also form consistent measurement geometry across images. Vision foundation models provide strong general-purpose features, but turning them into reliable measurement tools requires adapting them to the structured outputs of each clinical task. In this paper, we present CoG-Bio, which adapts a frozen DINOv3 foundation encoder into a single multi-task system for nine ultrasound biometry tasks spanning fetal, cardiac and vascular anatomy. Two low-rank adaptations of this encoder, a merge-refined predictor (MRP) and an independently adapted predictor (IAP), are trained with distinct histories and supervision weights, so that they produce complementary landmark configurations. For each image, the view disagreement of each predictor under fixed flip and crop policies sets a bounded fusion weight shared by all landmarks. Conditional shape repair corrects outlying endpoints, and caliper projection enforces the geometry defined by the annotation schema. On 2,384 development images, consistency weighting reduces task-macro mean radial error (MRE) from 26.40 to 26.16 pixels relative to equal averaging, and geometric correction further reduces it to 25.69 pixels. On the 1,281-image released nine-task benchmark, which played no role in selecting candidate configurations, the final system achieves 23.67 pixels, compared with 24.20 for MRP and 24.07 for equal averaging. Ablations and qualitative analyses isolate the contribution of each stage and identify where stable, geometrically valid predictions still fail, marking where human review remains necessary. Code is available at https://anonymous.4open.science/r/CoG-Bio-FF88/
