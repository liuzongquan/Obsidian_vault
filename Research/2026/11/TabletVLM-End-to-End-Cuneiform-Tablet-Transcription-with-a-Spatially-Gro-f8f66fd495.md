---
title: "TabletVLM: End-to-End Cuneiform Tablet Transcription with a Spatially Grounded Vision Language Model"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35339"
tags: ["TabletVLM", "楔形文字", "视觉语言模型"]
---

# TabletVLM: End-to-End Cuneiform Tablet Transcription with a Spatially Grounded Vision Language Model

提出端到端楔形文字转写视觉语言模型TabletVLM，配合课程式训练将符号错误率降至30.01%。

[阅读原文](https://arxiv.org/abs/2611.35339)

## 内容

arXiv:2611.35339v1 Announce Type: cross
Abstract: Transcription of cuneiform tablets requires solving spatial localization, reading-order reconstruction, and sign recognition across substantial variations in image quality, tablet condition, and scribal style. Most current approaches are detection-based, relying on sign-level bounding-box supervision, but existing cuneiform datasets often contain incomplete box annotations and inconsistent sign labels, limiting the reliable supervision available for training in this already low-resource domain. Obtaining additional sign-level annotations requires costly and time-consuming manual work. End-to-end image-to-sequence models offer an alternative by learning transcription directly from paired images and text; however, learning sign appearance, spatial alignment, and sequence structure jointly from limited full-tablet supervision remains challenging. We propose TabletVLM, a vision-language model for cuneiform transcription, and investigate how various training curricula can help improve convergence and transcription performance. On 4,805 held-out tablet-side images, the full curriculum achieved a pooled sign-error rate of 30.01 $\pm$ 1.03%, compared with 77.08 $\pm$ 0.05% for the recent eBL detector fine-tuned on our data, and 105.20% for TabletVLM trained without curriculum pretraining. On 879 held-out annotated signs, the full curriculum achieves 70.99 $\pm$ 2.09% peak-in-box localization during free generation. More broadly, our results suggest that end-to-end VLMs trained with structured curricula can help address limited and uneven supervision in low-resource visual recognition tasks.
