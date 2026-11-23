---
title: "EchoAlign: Echocardiography foundation model with multilevel report alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27517"
tags: ["EchoAlign", "超声心动图", "基础模型"]
---

# EchoAlign: Echocardiography foundation model with multilevel report alignment

发布基于287万段超声心动数据的EchoAlign视觉语言基础模型，按心脏结构对齐报告文本，10个外部集分类平均AUROC达0.890。

[阅读原文](https://arxiv.org/abs/2611.27517)

## 内容

arXiv:2611.27517v1 Announce Type: new
Abstract: Echocardiography assesses the structure and function of the heart. Cardiologists read each study across several standard views and report the findings visible in those views by cardiac structure. AI foundation models can learn to analyze these studies from clinical reports, reducing annotation burden and supporting clinical interpretation. However, existing models are trained by pairing each video with the full clinical report, including structures and findings its view does not show. This mismatch lets a model associate a finding with incidental or spurious signals rather than its visual evidence, which limits accuracy, anatomical grounding and clinical trust. Here we introduce EchoAlign, a vision-language foundation model developed on 2.87 million echocardiographic videos and images from 159 clinical centers. EchoAlign aligns each cardiac structure, video and study with its report text, and a visibility matrix restricts supervision to the views that actually depict each structure. We compare it with five public foundation models on 0.47 million test videos across ten unseen external datasets from more than 25 clinical centers. EchoAlign achieves the highest mean AUROC of 0.890 (95% CI, 0.881 to 0.897) for classification and the highest mean quadratic weighted kappa of 0.530 (95% CI, 0.511 to 0.544) for severity grading. Across 62 clinical findings, EchoAlign provides one model that detects findings, grades their severity, estimates measurements and segments cardiac structures.
