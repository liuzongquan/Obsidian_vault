---
title: "AnimalFarm: Auditing the Generation and Detection of Hateful Images Featuring Anthropomorphic Characters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27905"
tags: ["AnimalFarm", "仇恨图像检测", "拟人角色"]
---

# AnimalFarm: Auditing the Generation and Detection of Hateful Images Featuring Anthropomorphic Characters

构建拟人角色仇恨图像基准，生成图像中95.9%含仇恨内容，最强检测器GPT-5.5仅识别73.9%，并提出两种缓解方案。

[阅读原文](https://arxiv.org/abs/2611.27905)

## 内容

arXiv:2611.27905v1 Announce Type: new
Abstract: Anthropomorphic non-human characters have long been used to convey hateful messages targeting human groups, from Nazi-era propaganda to recent AI-generated imagery on social media. However, the safety risks posed by such imagery remain largely unexplored. We thus conduct the first systematic study of hateful image generation and detection involving anthropomorphic non-human characters. We construct a benchmark from conservatively screened source scenes, covering five character types and three image generation tasks: text-to-image generation, image editing, and conversational image generation. Across 14,250 scheduled queries, image generation systems produce images for 92.1\% of queries, of which 95.9\% contain hateful content. We further collect 4,370 hateful images and evaluate five popular hateful-content detectors. Even the strongest detector, GPT-5.5, identifies only 73.9\% of hateful images, while most detect fewer than 58\%. Our analysis reveals that existing detectors often misclassify hateful images as benign when their main subjects are non-human characters. We explore two effective mitigation approaches: a training-free pipeline that maps non-human characters back to human representations before classification and a detector fine-tuned for this type of hateful content. These approaches achieve F1 scores of 0.962 and 0.979, respectively. Our findings expose significant safety gaps in both image generation and hateful-content detection.
Disclaimer: This paper contains hateful text and imagery.
