---
title: "Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer's Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02381"
tags: ["阿尔茨海默", "图片描述", "视觉语言对齐"]
---

# Explainable Modeling of Picture Description Behavior with Vision-Language Alignment for Alzheimer's Detection

用Cookie Theft图片描述提取视觉语言对齐与语音节奏特征，结合可解释模型检测阿尔茨海默；患者级最佳AUC为0.819。

[阅读原文](https://arxiv.org/abs/2612.02381)

## 内容

arXiv:2612.02381v1 Announce Type: new
Abstract: Alzheimer's disease (AD) is a growing global health burden, yet established diagnostic pathways, which combine cognitive testing, neuroimaging, and fluid biomarkers, remain invasive, costly, or of limited accessibility. Picture description speech offers a low-cost, non-invasive window onto early cognitive and linguistic change, but the high-performing models applied to it are typically opaque, limiting clinical interpretability. We investigate whether pragmatic and temporal-acoustic markers derived from "Cookie Theft" picture descriptions can support interpretable AD classification. Using the Pitt Corpus, we extracted features through sentence-image alignment with vision-language models, capturing which picture regions were described, whether each region was mentioned or omitted, the spatial trajectory of topic switches, and discretized speech-pacing markers derived from forced alignment. These features were classified with three transparent models at session and patient level. At the session level, the classifiers reached AUCs of up to 0.742; Patient-level aggregation further improved 29 of 30 metric-configuration pairs: the best patient-level configuration achieved an accuracy of 0.746, sensitivity of 0.762, specificity of 0.715, F1 score of 0.799, and AUC of 0.819. Adding discretized pacing features did not improve classification. Feature-importance analysis showed that picture-content markers dominate, followed by pause-based temporal-acoustic features. Description-process maps and CLIP sentence-image alignment evaluation further supported interpretation of individual and group-level patterns. Pragmatic and temporal-acoustic markers, combined with interpretable models and patient-level aggregation, enable transparent AD classification from picture-description speech; performance remains below that of black-box systems, but the most informative markers are directly interpretable.
