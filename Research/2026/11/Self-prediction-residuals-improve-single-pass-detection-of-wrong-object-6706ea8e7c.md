---
title: "Self-prediction residuals improve single-pass detection of wrong-object boxes in grounded vision-language models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28632"
tags: ["自预测残差", "定位VLM", "错误检测"]
---

# Self-prediction residuals improve single-pass detection of wrong-object boxes in grounded vision-language models

用隐藏状态读框与写出框的残差检测错误目标框，AUROC提升0.026-0.049。

[阅读原文](https://arxiv.org/abs/2611.28632)

## 内容

arXiv:2611.28632v1 Announce Type: new
Abstract: Grounded vision-language models write boxes as text, and the mean probability of their coordinate tokens says little about whether a box is right. We study a single-pass signal for boxes on another object, which matter when only the object counts. A linear map, fitted per model to its own answers without labels, reads a box from the hidden state before writing. Its disagreement with the written box, the self-prediction residual, flags boxes on another object although the read-out is far less accurate; the residual's weight was fixed with labels on two models. On a replication list of 1,200 RefCOCOg test items, the residual, averaged over six models, raises the detection of these errors for each of fifteen single-pass scores, by 0.026 to 0.049 in area under the receiver operating characteristic curve (AUROC) on a label-free probe and probes trained on 2,000 labelled items. Over all errors, adding it to the label-free probe moves AUROC, averaged over the models, by less than 0.02 (95% interval). With a fifth of answers reviewed, the share of all errors caught moves from 0.518 to 0.524, that of boxes on another object from 0.505 to 0.607 (post hoc): the residual changes which errors are found, not how many, and in cost-weighted recall it breaks even when such a box costs about 0.86 times another error, and its gain is positive in point estimate at equal costs. These gains come from RefCOCOg lists of MS-COCO images.
