---
title: "Digitization of Analogue Gauges using Computer Vision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26262"
tags: ["仪表读数", "ResNet18", "计算机视觉"]
---

# Digitization of Analogue Gauges using Computer Vision

比较OpenCV、ResNet18与VGG19识别模拟仪表，ResNet18在1848张压力表图像上达97.3%准确率。

[阅读原文](https://arxiv.org/abs/2611.26262)

## 内容

arXiv:2611.26262v1 Announce Type: cross
Abstract: Analogue gauges remain prevalent in manufacturing industries for measuring physical quantities, yet manual monitoring by operators introduces human error and operational inefficiency. This research developed and evaluated an automated gauge reading system using computer vision and deep learning techniques. Three hybrid approaches were implemented and compared: OpenCV with Scikit-Image (traditional computer vision), OpenCV with ResNet18, and OpenCV with VGG19 (deep learning approaches). A comprehensive dataset of 1,848 pressure gauge images (0-10 BAR range) was curated through web scraping, synthetic generation, and augmentation techniques. The experimental results demonstrate that ResNet18 significantly outperforms the alternatives, achieving an accuracy of 97.3%, compared to VGG19's 64.4% and Scikit-Image's 63.8%. The study validates the effectiveness of residual learning architectures for industrial gauge digitization, providing a robust foundation for Industry 5.0 automation applications.
