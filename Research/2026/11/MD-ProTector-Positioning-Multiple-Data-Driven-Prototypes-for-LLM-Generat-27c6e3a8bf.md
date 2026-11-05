---
title: "MD-ProTector: Positioning Multiple Data-Driven Prototypes for LLM-Generated Text Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.10459"
tags: ["MD-ProTector", "文本检测", "原型"]
---

# MD-ProTector: Positioning Multiple Data-Driven Prototypes for LLM-Generated Text Detection

提出MD-ProTector多原型LLM文本检测方法，在MAGE、RAID等基准取得领先AvgRec与AUROC。

[阅读原文](https://arxiv.org/abs/2608.10459)

## 内容

arXiv:2608.10459v2 Announce Type: replace-cross
Abstract: As LLM-generated content becomes more sophisticated, detection systems for distinguishing those texts from human-written text must operate at scale while handling diverse writing styles, domains, languages, and generator models. Input-only encoder detectors are suitable for practical deployment setting, but standard binary classification supplies only the class label and does not explicitly organize the substantial variation within either class. We propose MD-ProTector, which represents each class with multiple trainable reference vectors in the encoder embedding space, referred to as prototypes. These prototypes provide separate decision boundaries for different groups of texts within the same class. However, adding multiple prototypes alone does not determine which variation each prototype should represent. MD-ProTector addresses this problem with Prototype Positioning loss, which separates class-level structure from the within-class variation that differentiates individual prototypes. Evaluated across five settings from three large-scale benchmarks covering domain, generator, language, and adversarial variation, MD-ProTector achieves the highest AvgRec on MAGE CDCM and RAID and the highest AUROC and lowest FPR95 on RAID among the compared encoder-based methods.
