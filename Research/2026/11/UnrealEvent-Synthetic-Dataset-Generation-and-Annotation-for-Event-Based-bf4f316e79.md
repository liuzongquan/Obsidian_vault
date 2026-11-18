---
title: "UnrealEvent: Synthetic Dataset Generation and Annotation for Event-Based Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23078"
tags: ["UnrealEvent", "事件相机", "合成数据集"]
---

# UnrealEvent: Synthetic Dataset Generation and Annotation for Event-Based Vision

论文发布UnrealEvent，在虚幻引擎5.5中自动生成事件相机合成数据集与YOLO标注，并评测合成到真实的性能差距。

[阅读原文](https://arxiv.org/abs/2611.23078)

## 内容

arXiv:2611.23078v1 Announce Type: new
Abstract: Event-based cameras provide high temporal resolution, low power consumption, and a high dynamic range, but progress in event-based object detection remains constrained by the scarcity of annotated training data. To solve this issue, this paper introduces the tool UnrealEvent, a synthetic dataset-generation pipeline implemented in Unreal Engine 5.5. The pipeline combines a V2E-inspired event-frame generator with EasySynth semantic-rendering passes, allowing rendered level sequences to be converted into paired event representations and YOLO-format bounding-box annotations without manual labeling. Events are generated from per-pixel log-luminance differences between consecutive frames, with contrast thresholds sampled independently from a normal distribution to emulate the fabrication-induced threshold mismatch of real sensors. Using this pipeline, we provide a synthetic dataset and evaluate YOLOv8 detectors under synthetic, zero-shot real, and real fine-tuning training on eTraM. The results show strong in-domain synthetic performance but a substantial synthetic-to-real gap, especially for pedestrians. Fine-tuning on a small real subset improves real-domain performance, while the remaining gap highlights the importance of asset diversity and sensor calibration.
