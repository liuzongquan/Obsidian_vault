---
title: "Efficient Post-hoc Calibration in Object Detection without Held-Out Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01529"
tags: ["置信度校准", "目标检测", "D-ECE"]
---

# Efficient Post-hoc Calibration in Object Detection without Held-Out Data

提出无需留出集的事后校准方法，复用训练数据并以更严格真正例定义正则化，在COCO上将D-ECE从1.3降至0.4。

[阅读原文](https://arxiv.org/abs/2612.01529)

## 内容

arXiv:2612.01529v1 Announce Type: new
Abstract: Although deep neural networks have demonstrated strong performance in object detection, they often provide overconfident predictions, limiting their reliability in safety-critical scenarios. Confidence calibration is crucial for aligning predicted confidence with actual accuracy. While post-hoc calibration is common in classification, its application in object detection is limited, mainly due to the need for a separate held-out dataset, which is often unavailable in data-scarce scenarios. In this paper, we introduce a data-efficient post-hoc calibration method for object detectors that eliminates the need for a dedicated held-out calibration set. Our approach ultimately breaks with establish conventions and reuses training data for post-hoc calibrator optimization without being excluded from detector training. To counteract potential overfitting, we propose a stricter definition of true positives during calibration, effectively regularizing the confidence adjustment. This enables robust calibration without sacrificing training data or increasing model complexity. Extensive experiments demonstrate the strong performance of our method, outperforming both train-time and post-hoc calibration. For instance, on COCO, our approach reduces the D-ECE from 1.3 (with held-out calibration set) to just 0.4. These results highlight a simple, effective, and highly data-efficient solution for calibrating object detectors in real-world applications.
