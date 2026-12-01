---
title: "VoteAlign: SVM-Confirmed Mean Fusion for Low-False-Positive Adversarial Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39359"
tags: ["VoteAlign", "对抗检测", "CLIP"]
---

# VoteAlign: SVM-Confirmed Mean Fusion for Low-False-Positive Adversarial Detection

提出VoteAlign，融合CLIP多层头分数并用SVM确认告警，在降低虚警的同时将对抗检测率较最强基线提高8.64%。

[阅读原文](https://arxiv.org/abs/2611.39359)

## 内容

arXiv:2611.39359v1 Announce Type: cross
Abstract: Adversarial attacks pose a persistent threat to vision--language models. Many detectors flag images by thresholding scores based on internal features, changes in model responses to image transformations, or image--text similarity. When normal images score as high as attacks, a threshold that catches those attacks also flags the normal images. We propose VoteAlign to improve detection while reducing false alarms. It averages head scores based on several CLIP layers and sets the threshold on normal images. A fixed linear support vector machine uses the same encoding to check alarms and can reject high-scoring normal images at that threshold. Under the same conditions, VoteAlign led the strongest baseline by 8.64% in detection rate and cut false alarms from four to three.
