---
title: "Where slide-level foundation-model classifiers fail on atypical breast lesions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19630"
tags: ["病理基础模型", "乳腺非典型病变", "失败分析"]
---

# Where slide-level foundation-model classifiers fail on atypical breast lesions

分析四个病理基础模型在乳腺非典型病变上的失败模式，发现切片级标签与注意力排序造成分类瓶颈。

[阅读原文](https://arxiv.org/abs/2611.19630)

## 内容

arXiv:2611.19630v1 Announce Type: new
Abstract: Whether a ductal breast lesion is called atypical hyperplasia or low-grade carcinoma in situ increasingly determines surgery. However, slide-level classifiers built on pathology foundation models (PFMs) perform worst on these lesions. Using four PFMs, cross-validation on BRACS and preregistered hypotheses, we studied where the classification of atypia fails. Because slides are labelled with their most severe lesion, only 39% of the slides with annotated atypical ductal hyperplasia (ADH) were labelled ADH. Attention ranked the lesion high but rarely first, and showing the model only the lesion helped little, whereas classifiers trained per decision with lesion-level labels improved all four atypical boundaries. ADH regions inserted into benign slides raised the probability of malignancy more than that of atypia. In a hospital with pathologist-labelled single-subtype slides and in HISTAI, benign slides were scored closer to lesions and triage specificity fell from 0.48-0.53 to 0.00-0.07 and 0.22.
