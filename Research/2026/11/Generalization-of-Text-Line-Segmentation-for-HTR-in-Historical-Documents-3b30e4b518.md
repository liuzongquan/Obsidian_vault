---
title: "Generalization of Text Line Segmentation for HTR in Historical Documents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24726"
tags: ["文本行分割", "历史文档", "HTR"]
---

# Generalization of Text Line Segmentation for HTR in Historical Documents

评估Hi-SAM、YOLO和RT-DETR在九套历史文档上的文本行分割泛化性及少样本微调，CRNN字符错误率每页2.48%-7.07%。

[阅读原文](https://arxiv.org/abs/2611.24726)

## 内容

arXiv:2611.24726v1 Announce Type: new
Abstract: In this paper we investigate the generalization capability of state-of-the-art object detection models (Hi-SAM, YOLO, and RT-DETR) for the automatic segmentation of text lines in historical documents. Generalization is needed because it is not practical for museums and archives to produce large amounts of labeled samples for each new collection. We also evaluate the few-shot setting by fine-tuning the networks with only a small number of training samples per target dataset. To this end, we use nine different datasets that differ significantly in visual layout and language. Additionally, we discuss why mean average precision (mAP), a classic evaluation metric for object detection, is insufficient for assessing the quality of a text line segmentation model. Depending on the dataset, our CRNN models achieve character error rates (CER) ranging from 2.48% to 7.07% per page for the segmented text lines. This is sufficient for reading comprehension and simple text searches. Finally, we quantify the resource and time requirements of training and inference in different use case settings. This forms the basis for more informed decisions about model and hardware choices based on available resources.
