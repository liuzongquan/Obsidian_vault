---
title: "A Paired RGB-Thermal Benchmark and the MaxSPD-YOLO Detector for Small Road-User Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38072"
tags: ["MaxSPD-YOLO", "RGB-T热成像", "小目标检测"]
---

# A Paired RGB-Thermal Benchmark and the MaxSPD-YOLO Detector for Small Road-User Detection

基于FLIR构建配对RGB-热成像基准并选出MaxSPD-YOLO11n，RGB与热成像小目标AP均有提升但延迟更高。

[阅读原文](https://arxiv.org/abs/2611.38072)

## 内容

arXiv:2611.38072v1 Announce Type: cross
Abstract: Detecting distant pedestrians, cyclists, and cars remains challenging for lightweight detectors, as these objects often occupy only a few pixels in driving images. This study investigates whether architectural changes that improve small-object detection can benefit both RGB and thermal modalities. We construct a paired benchmark from FLIR ADAS v1.3, annotating 52,857 objects in RGB images across 9,598 paired frames with shared data splits. Using this benchmark, we evaluate eleven YOLO configurations in both modalities with three training seeds each (66 runs). The configuration selected on validation, MaxSPD-YOLO11n, combines higher-resolution (P2-P4) detection heads, space-to-depth downsampling, and a MaxViT block. Compared with YOLO11n, it improves test AP50:95 from 37.9% to 40.3% in RGB and from 28.2% to 29.9% in thermal. Small-object AP also increases from 31.5% to 36.0% in RGB and from 21.0% to 22.8% in thermal. The model has 43% fewer parameters but requires more computation and has a higher forward-pass latency (13.8 vs. 6.4 GFLOPs; 1.68 vs. 0.92 ms). Ablation results suggest that the P2-P4 detection layout accounts for much of the small-object improvement.
