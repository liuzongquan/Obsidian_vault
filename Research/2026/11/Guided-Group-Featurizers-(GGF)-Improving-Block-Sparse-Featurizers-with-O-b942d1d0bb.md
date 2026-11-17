---
title: "Guided Group Featurizers (GGF): Improving Block-Sparse Featurizers with Object-Guided Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18861"
tags: ["GGF", "块稀疏特征", "可解释性"]
---

# Guided Group Featurizers (GGF): Improving Block-Sparse Featurizers with Object-Guided Learning

提出目标引导的块稀疏特征器GGF，分组语义一致性94.1%，优于SLiCS与监督版BSF。

[阅读原文](https://arxiv.org/abs/2611.18861)

## 内容

arXiv:2611.18861v1 Announce Type: new
Abstract: Block-sparse featurizers (BSFs) use groups of learned directions to capture the multidimensional structure of visual concepts. However, grouping alone does not ensure that information about a concept is consolidated within a single group. We introduce Guided Group Featurizers (GGF), a novel object-guided extension that uses object annotations for initialization and training while preserving the BSF architecture. We assess whether each group's strongest response regions share an object type, part or material across images. Blinded reviews give GGF groups an average semantic coherence score of $94.1\pm0.9$%, versus $83.0\pm1.9$% for SLiCS and $65.3\pm2.2$% for supervised Vanilla BSF. GGF's consolidation advantage extends to unguided categories: one selected group per category covers $65.6\pm2.4$% of target-containing crops, versus $58.2\pm2.2$% for supervised Vanilla BSF, at approximately 5% false-positive rates for both. Across COCO and VOC, GGF also improves single-group object Capture and localization over Vanilla BSFs, SLiCS and Concept-SAE. Its groups produce more focused and reproducible object responses while supporting recognition and retaining associations under rotation, scale and brightness changes. GGF also uses fewer learned parameters than Concept-SAE and shorter recorded VOC training loops than both supervised alternatives. These findings support object guidance for organizing more interpretable BSF groups and show that response concentration extends to categories excluded from guidance.
