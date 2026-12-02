---
title: "Confidence Calibration Across Tiling Configurations in Sliced Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01706"
tags: ["切片推理", "置信度校准", "PVC-M"]
---

# Confidence Calibration Across Tiling Configurations in Sliced Object Detection

研究切片目标检测中拼接分数在不同切分配置下的校准问题，并提出PVC-M方法改善校准误差。

[阅读原文](https://arxiv.org/abs/2612.01706)

## 内容

arXiv:2612.01706v1 Announce Type: new
Abstract: Sliced inference merges detections from overlapping image crops. We study whether merged scores stay calibrated when tiling changes, using COCO, PASCAL VOC and two frozen COCO-trained detectors that were not trained with slicing. With candidates and inference held fixed, calibrators are fitted on three configurations and evaluated on five held-out configurations after freezing method selection and tests. Raw localization-aware expected calibration error (LaECE0) rises from 21.8 and 12.3 on the full image to 60.2 and 39.4 on held-out COCO tilings. PVC-M calibrates per view type, fuses without counts, then recalibrates using the fraction of covering views that missed the candidate. It achieves 11.0 and 12.7 on those tilings, versus 11.9 and 14.2 for per-view calibration alone, and wins all ten frozen LaECE0 comparisons. Post hoc controls show that giving competitors the same recalibration stage puts the best baseline within 0.3 points in three of four settings. The advantage does not transfer to absolute or squared error. The frozen candidate-association rule also costs one detector 9.5 full-image AP points. Removing it restores AP and eliminates a reliable lead over the strongest baseline. Overall AP falls under slicing in the studied regime.
