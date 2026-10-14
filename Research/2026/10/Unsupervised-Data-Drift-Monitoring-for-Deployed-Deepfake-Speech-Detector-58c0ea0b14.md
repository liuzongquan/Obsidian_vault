---
title: "Unsupervised Data Drift Monitoring for Deployed Deepfake Speech Detectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16826"
tags: ["漂移监测", "深度伪造语音", "无监督"]
---

# Unsupervised Data Drift Monitoring for Deployed Deepfake Speech Detectors

提出无监督漂移监测器，基于检测器嵌入的马氏距离路由不熟悉输入，降低深度伪造接受风险。

[阅读原文](https://arxiv.org/abs/2610.16826)

## 内容

arXiv:2610.16826v1 Announce Type: cross
Abstract: Deepfake speech detectors are typically evaluated as binary classifiers on fixed benchmarks, but deployed systems face evolving attacks, codecs, speakers, and recording conditions, with labels unavailable during operation. This makes it difficult to know when a detector operates in familiar conditions and can be relied on. We propose an unsupervised drift monitor that operates on the internal embeddings of a deployed detector. The monitor compares each input against bona fide and spoof references using regularized Mahalanobis distances. These distances define trusted, ambiguous, and novel regions of the detector embedding space, allowing unfamiliar inputs to be routed for review. We evaluate the monitor on four modern detectors on three datasets. The monitor raises alerts for dataset mismatches and substantially reduces the security-critical case of accepting deepfakes at the cost of reduced automatic coverage. The results also show that drift affects both classes: bona fide recordings can move away from the training reference, increasing alert rates even in in-domain settings. Our findings suggest that deployed deepfake speech detectors should be treated not only as a binary classification, but also as a reliability problem.
