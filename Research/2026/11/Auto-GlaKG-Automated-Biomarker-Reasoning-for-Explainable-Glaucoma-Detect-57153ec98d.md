---
title: "Auto-GlaKG: Automated Biomarker Reasoning for Explainable Glaucoma Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11258"
tags: ["Auto-GlaKG", "青光眼检测", "知识图谱推理"]
---

# Auto-GlaKG: Automated Biomarker Reasoning for Explainable Glaucoma Detection

Auto-GlaKG用ResNet50预测生物标志物并由知识图谱规则聚合，689张眼底图五折交叉验证AUC达0.951。

[阅读原文](https://arxiv.org/abs/2611.11258)

## 内容

arXiv:2611.11258v1 Announce Type: cross
Abstract: Interpretable glaucoma detection requires a transparent connection between fundus images, clinically meaningful biomarkers, and diagnostic predictions. Knowledge graph (KG) reasoning provides this structure, but performance measured using annotated biomarkers does not establish performance when only images are available. We present Auto-GlaKG, an automated framework that combines image-based biomarker prediction with fixed clinical-prior rules. A ResNet50 network predicts the cup-to-disc ratio (CDR) and six morphological signs using biomarker supervision, and a KG reasoner aggregates their signed rule contributions into a glaucoma score. On 689 fundus images evaluated using stratified, group-aware five-fold cross-validation, Auto-GlaKG achieves a pooled area under the receiver operating characteristic curve (AUC) of 0.951 (95\% confidence interval: 0.931--0.969), with sensitivity of 0.970 and specificity of 0.779. The matched image classifier also achieves an AUC of 0.951, while the rule stage adds 0.2~ms per image. Replacing predicted CDR with its annotation increases fold-mean AUC from 0.953 to 0.995. The framework provides an explicit rule-level account of image-based predictions and identifies CDR estimation as a priority for validation using independently measured biomarkers.
