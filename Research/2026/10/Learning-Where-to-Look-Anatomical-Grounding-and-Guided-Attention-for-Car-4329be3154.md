---
title: "Learning Where to Look: Anatomical Grounding and Guided Attention for Cardiac MRI Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.39899"
tags: ["CARA-VL", "心脏MRI", "视觉语言模型"]
---

# Learning Where to Look: Anatomical Grounding and Guided Attention for Cardiac MRI Vision-Language Models

构建心脏MRI解剖定位与临床问答数据集并提CARA-VL，用解剖路由注意力按问题引导解码器关注区域。

[阅读原文](https://arxiv.org/abs/2609.39899)

## 内容

arXiv:2609.39899v3 Announce Type: replace
Abstract: Cardiac magnetic resonance imaging (CMR) enables assessment of cardiac anatomy, ventricular function, and myocardial tissue characteristics. Clinicians interpret these images by identifying cardiac structures and focusing on the regions relevant to each clinical question, motivating anatomically guided vision-language models (VLMs). Yet CMR-specific supervision for anatomical localisation and clinical question answering remains limited. To address this gap, we investigate fine-grained CMR visual question answering through anatomical grounding and guided attention. We construct 128,915 anatomical-grounding and 42,799 clinical QA pairs across short-axis cine, late gadolinium enhancement, and long-axis cine. These datasets support anatomical recognition, localisation, and clinical assessment without requiring paired reports for individual training images. To help the model learn where to look, we introduce Cardiac Anatomy-Routed Attention (CARA), which selects predicted anatomical priors according to the question and guides decoder attention with learned task-specific strengths. Combining anatomical grounding pretraining with CARA yields our model, CARA-VL. Experiments demonstrate CARA-VL's strengths in clinical assessment and regional localisation across CMR imaging settings, with promising generalization to an external clinical cohort. Together, our data and method provide a practical framework for studying and advancing cardiac visual understanding in VLMs. We will release the QA data derived from public datasets upon publication.
