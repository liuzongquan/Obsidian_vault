---
title: "CARET: Clinical Assertion-Aware Residual Calibration for Medical Image-Text Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18811"
tags: ["CARET", "图像文本对齐", "断言感知"]
---

# CARET: Clinical Assertion-Aware Residual Calibration for Medical Image-Text Alignment

提出参数高效图像侧适配方法CARET，用有界残差区分显式、否定、不确定与未提及的临床断言。

[阅读原文](https://arxiv.org/abs/2611.18811)

## 内容

arXiv:2611.18811v1 Announce Type: new
Abstract: Medical vision--language models align radiographs with free-text reports, but radiology language distinguishes explicit findings, negation, uncertainty, and omission. Treating these report states as interchangeable during feature adaptation can change image predictions without supporting visual evidence. We introduce CARET, a parameter-efficient image-side adaptation method that retains pretrained image and text encoders and uses paired positive and negative clinical statements to define a low-dimensional semantic correction space. A bounded residual adjusts image features along these directions, while assertion-aware supervision distinguishes explicitly present and absent findings from uncertain or unmentioned ones. At inference, the adapter requires only an image; textual references remain fixed. In zero-shot classification, CARET achieves 67.80\% accuracy on CheXpert 5$\times$200 and 65.20\% on RSNA. These scores exceed the published CLEFT-LoRA results by 1.06 and 0.27 percentage points, respectively. Comparisons to literature baselines are informative but not controlled for differences in pretraining and evaluation protocols. Ablations across eight components identify the four-state distinction and assertion objective as major contributors, with task-dependent effects for nonmention preservation and pair alignment.
