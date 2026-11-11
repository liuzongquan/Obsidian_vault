---
title: "Evidence-Grounded Iterative Reasoning for the Diagnosis of Diffuse Cystic Lung Diseases"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12981"
tags: ["DCLDs-EIR", "多模态推理", "医学诊断"]
---

# Evidence-Grounded Iterative Reasoning for the Diagnosis of Diffuse Cystic Lung Diseases

提出证据驱动的迭代推理框架诊断弥漫性囊性肺病，用多视图分割与知识图谱闭环修正假设。

[阅读原文](https://arxiv.org/abs/2611.12981)

## 内容

arXiv:2611.12981v1 Announce Type: new
Abstract: Overlapping imaging manifestations complicate the differential diagnosis of Diffuse Cystic Lung Diseases (DCLDs), while limited annotated data constrain supervised model development. Multimodal Large Language Models (MLLMs) can integrate imaging and clinical information, but their diagnostic reasoning remains limited by incomplete volumetric perception and insufficient grounding in disease-specific evidence. We propose DCLDs-EIR, an evidence-grounded iterative reasoning framework coupling diagnostic hypothesis refinement with multimodal evidence acquisition and verification. Multiview renderings of predicted lung and cyst segmentations characterize global cyst distributions and initialize the differential diagnosis. Competing hypotheses guide axial CT inspection to identify local findings that, together with clinical context, inform retrieval from a disease-specific knowledge graph. Accumulated patient observations and retrieved knowledge are jointly assessed for diagnostic support and refutation to revise the diagnostic state. Updated hypotheses and unresolved distinctions guide subsequent inspection, forming a feedback loop between evidence acquisition and hypothesis verification. Multicenter evaluation demonstrates that DCLDs-EIR consistently improves diagnostic accuracy over baselines and enables traceable differential diagnosis through explicit links between diagnostic hypotheses, patient observations, and disease-specific knowledge.
