---
title: "When Annotation Patterns Are Learned: Skin-Tone Dependence in Dermatology Concepts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30901"
tags: ["皮肤色调", "概念标注", "SkinCon"]
---

# When Annotation Patterns Are Learned: Skin-Tone Dependence in Dermatology Concepts

审计SkinCon发现红斑在深色皮肤的标注几率仅为浅色皮肤的0.17倍。

[阅读原文](https://arxiv.org/abs/2610.30901)

## 内容

arXiv:2610.30901v1 Announce Type: new
Abstract: Concept bottleneck models (CBMs) let clinicians inspect and correct skin disease diagnoses through clinical concepts, but only if the concept annotations are reliable. We therefore audit the reliability of SkinCon, a widely used dermatology concept dataset, across skin tones. Within the same disease and with near duplicates removed, erythema is annotated far less often on dark than on light skin, with an odds ratio of 0.17. In contrast, hyperpigmentation and hypopigmentation are annotated more often, with odds ratios of 6.2 and 4.5, respectively. We refer to this pattern as tone-dependent concept annotation. An evidential concept model trained on these annotations learns the same pattern and reproduces it on unseen images. Such a model may agree with potential erythema omissions rather than contradict them. Consistent with this, three label error detectors underperform a disease-only baseline at finding erythema that dermatologist captions mention but SkinCon labels as absent. The three detectors are based on confident learning, training dynamics, and the model's own evidential uncertainty. Concept annotations should thus be audited within each subgroup before explanations built on them can be trusted.
