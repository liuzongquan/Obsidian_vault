---
title: "Evaluating and Improving Concept Prediction Models for Histopathological Discovery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02224"
tags: ["HistoConceptBench", "概念预测", "病理"]
---

# Evaluating and Improving Concept Prediction Models for Histopathological Discovery

提出病理概念预测基准HistoConceptBench，发现概念共激活是可靠发现的障碍，微调加稀疏化可改善。

[阅读原文](https://arxiv.org/abs/2612.02224)

## 内容

arXiv:2612.02224v1 Announce Type: new
Abstract: Histopathology models predict molecular alterations, patient outcomes, and treatment responses with remarkable accuracy. Although interpretability techniques can expose image regions relevant to the model predictions, translating such visual information into human-interpretable biomarkers remains challenging. A promising approach is to use a contrastive vision-language model (VLM) with a pathology-specific concept bank to predict the presence of pre-defined concepts in relevant image patches. To evaluate this approach, we introduce a new concept prediction benchmark called HistoConceptBench and assess three VLMs. Our analysis suggests that concept co-activation connected to the geometry of the image embedding space is a major barrier to reliable discovery. We then explore methods to improve concept prediction and find that combining finetuning with sparsification enhances concept predictability at low co-activation. Finally, we demonstrate the potential of improved concept prediction models for (re-)discovering diagnostic and survival-associated biomarkers. We make our benchmark available at: https://github.com/microsoft/HistoConceptBench.
