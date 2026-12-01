---
title: "Real-time pedestrian attribute recognition with YOLOv8 and ResNet18"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.21200"
tags: ["YOLOv8", "行人属性", "ResNet18"]
---

# Real-time pedestrian attribute recognition with YOLOv8 and ResNet18

评估YOLOv8n与ResNet18的行人属性识别流程，在PETA上性别准确率0.8087、PETA-35 mA为0.7249。

[阅读原文](https://arxiv.org/abs/2606.21200)

## 内容

arXiv:2606.21200v2 Announce Type: replace
Abstract: Pedestrian attribute recognition (PAR) predicts semantic labels from pedestrian images and has applications in video retrieval and human-centred graphics. This paper evaluates ResNet18 classifiers for gender, four-class age-group prediction, and multi-attribute recognition using PETA and PA-100K dataset crops. On the PETA identity-split test set, gender accuracy is 0.8087; four-class age-group accuracy is 0.5481 with macro-F1 of 0.3914; and PETA-35 mean accuracy-based mA is 0.7249, with mean average precision (mAP) of 0.5284. The YOLOv8n detector finds a person in 79.02% of PETA test crops, but detection-to-attribute accuracy was not measured end to end. On the eight targets shared by PETA and PA-100K, combined training yielded lower mA than PETA-only training, with the drop consistent across seeds. Batch-one stage latency was measured on an NVIDIA RTX 5060 GPU.
