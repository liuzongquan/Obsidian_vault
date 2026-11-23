---
title: "Language as the Interface: Foundation-Model Contrastive Learning Links Transcriptomes and Electrophysiology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37024"
tags: ["LangPatch", "Patch-seq", "对比学习"]
---

# Language as the Interface: Foundation-Model Contrastive Learning Links Transcriptomes and Electrophysiology

提出LangPatch，用语言接口对比学习对齐Patch-seq转录组与电生理。

[阅读原文](https://arxiv.org/abs/2609.37024)

## 内容

arXiv:2609.37024v2 Announce Type: replace
Abstract: Integrating transcriptomic and electrophysiological data is essential for building multimodal foundation models for neuroscience. Patch-seq provides paired measurements of gene expression and intrinsic electrophysiology from the same neuron, establishing a basis for training cross-modal models. Here we introduce LangPatch, a foundation-model-based contrastive learning framework that uses paired Patch-seq data to align pretrained GenePT representations with electrophysiological phenotypes through a language-based interface. Gene descriptions and verbalized electrophysiological profiles are embedded by the same frozen text encoder. A context adapter and projection modules connect the modalities through paired contrastive learning. Across mouse visual, mouse motor, and human cortical cohorts, LangPatch achieves the highest mean transcriptome-to-electrophysiology prediction correlation among the evaluated foundation-model and representation-learning methods. It also improves held-out cross-modal alignment in the two mouse cohorts (FOSCTTM 0.107 and 0.135, against 0.208 and 0.222 for JAMIE, an existing cross-modal Patch-seq imputation method). It predicts transcriptomic family, type, cortical layer, and marker-gene expression from electrophysiology, exceeding other baselines on most endpoints. The method transfers across brain areas, laboratories and species: a model trained on mouse visual cortex predicts electrophysiology in motor cortex with approximately 70% correlation retention and in human cortex with 47%; a model trained on human cortex predicts mouse electrophysiology with 63% correlation retention, and the method applies to another laboratory's electrophysiological features without retraining. Together, these results demonstrate alignment between molecular and functional representations of neurons, providing a building block for multimodal foundation models in neuroscience.
