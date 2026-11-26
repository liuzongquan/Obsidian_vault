---
title: "Automated open-set multi-view seahorse re-identification from underwater photograph sequences"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.39857"
tags: ["海马重识别", "开放集", "DINOv3"]
---

# Automated open-set multi-view seahorse re-identification from underwater photograph sequences

面向水下照片序列的开放集海马重识别，融合DINOv3分类、描述子检索与局部特征几何校验，全库条件下归一化准确率0.91。

[阅读原文](https://arxiv.org/abs/2610.39857)

## 内容

arXiv:2610.39857v3 Announce Type: replace
Abstract: Automated animal re-identification from photograph sequences can facilitate minimally invasive Capture-Mark-Recapture studies at scale. Yet, photographs taken during an observation session can vary greatly in quality, not always providing the necessary information for accurate re-identification. In this paper, we present new methods for open-set re-identification from image sequences. We train and evaluate taxonomic classification, sex determination and re-identification models on a dataset of 35,853 photographs of 473 individual seahorses observed in the wild. Combining the photographs of an observation improves all three tasks. For species and sex, a linear probe on DINOv3 embeddings classifies each photograph, and we average the logits over the photographs of an observation. For open-set re-identification, we retrieve candidate individuals with a fine-tuned MiewID descriptor, and weight each photograph by a learned relevance score. Local feature matching with ALIKED and LightGlue combined with a geometric check with RANSAC that keeps only the consistent matches then reranks the candidates. A logistic model estimates the probability that the individual is already in the gallery. A maximum a posteriori rule then chooses between the best-matching identity and a new individual. This method reaches a normalised accuracy of 0.91 when the gallery holds every past observation of each individual, and 0.82 when it holds only one.
