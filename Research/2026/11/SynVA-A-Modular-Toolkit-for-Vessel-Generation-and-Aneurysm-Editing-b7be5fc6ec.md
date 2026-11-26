---
title: "SynVA: A Modular Toolkit for Vessel Generation and Aneurysm Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17620"
tags: ["SynVA", "血管网格生成", "动脉瘤合成"]
---

# SynVA: A Modular Toolkit for Vessel Generation and Aneurysm Editing

发布SynVA工具包，用流匹配生成血管网格并合成解剖合理的动脉瘤，开源5万样本数据集。

[阅读原文](https://arxiv.org/abs/2605.17620)

## 内容

arXiv:2605.17620v3 Announce Type: replace-cross
Abstract: Intracranial aneurysms (IAs), characterized by unpredictable growth and risk of rupture, are a major cause of stroke and can lead to life-threatening hemorrhages with high mortality and long-term disability. With aging populations, the incidence and overall burden of cerebrovascular diseases are expected to increase, highlighting the need for scalable approaches to analyze complex medical data and improve population-level understanding of these conditions. While digital twins and deep learning offer promising avenues for improving diagnosis, prognosis, and treatment, their effectiveness is limited by the scarcity of large-scale, high-quality medical data and corresponding labels. We present Synthetic VAsculature (SynVA), a modular toolkit for vascular mesh generation and anatomically consistent aneurysm synthesis. SynVA combines novel flow-matching-based methods for generating healthy vessel meshes with learning-based approaches for anatomy-conditioned aneurysm mesh generation; it computes aneurysms from pre-existing vascular geometries rather than generating them in isolation. In addition, we introduce the SynVA procedural model for vascular and aneurysm synthesis based solely on physiological principles and statistical priors, which enables the generation of large-scale datasets. To this end, we release a dataset of 50,000 fully labeled mesh samples for a variety of downstream vision tasks. Extensive quantitative and qualitative evaluations show that SynVA generates realistic vessel geometries and anatomically plausible aneurysms, with only minor trade-offs between expert-perceived realism and similarity to real aneurysms. Moreover, pretraining on SynVA data improves point-cloud segmentation and morphological parameter estimation on real data. Code will be released upon acceptance.
