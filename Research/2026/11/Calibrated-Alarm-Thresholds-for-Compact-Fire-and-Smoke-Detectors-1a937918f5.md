---
title: "Calibrated Alarm Thresholds for Compact Fire and Smoke Detectors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11757"
tags: ["火焰烟雾检测", "保形预测", "报警阈值"]
---

# Calibrated Alarm Thresholds for Compact Fire and Smoke Detectors

用分裂保形方法按漏检率目标标定图像级报警阈值，两个紧凑检测器在0.5固定阈值下漏检17.3%与8.4%，标定后满足10%/5%/1%目标。

[阅读原文](https://arxiv.org/abs/2611.11757)

## 内容

arXiv:2611.11757v1 Announce Type: cross
Abstract: Compact object detectors such as YOLOv8n are a common choice for camera-based fire and smoke detection on low-power devices. These detectors are usually evaluated with box-level metrics such as mean average precision, and their outputs are turned into decisions with a fixed confidence threshold such as 0.25 or 0.5. A fire monitoring system, however, makes one decision per image: raise an alarm or not. In this paper we evaluate two publicly available compact detectors on the D-Fire test set at the image level. We compare three simple rules for turning box detections into one alarm score per image, and we use a split conformal procedure to choose the alarm threshold from held-out images so that the expected fraction of missed fire and smoke images stays below a chosen target. We find that the same fixed threshold leads to very different miss rates for the two detectors, 17.3 and 8.4 percent at a threshold of 0.5, while the calibrated threshold meets miss-rate targets of 10, 5 and 1 percent for both detectors and all three rules. At a 5 percent target, the false alarm rate on images without fire or smoke stays between 1.2 and 3.0 percent. We also find that smoke-only images stay below the target even when the overall target is met, and we describe the main failure cases.
