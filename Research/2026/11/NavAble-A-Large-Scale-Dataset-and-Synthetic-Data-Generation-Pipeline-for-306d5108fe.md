---
title: "NavAble: A Large-Scale Dataset and Synthetic Data Generation Pipeline for Blind Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.19330"
tags: ["NavAble", "盲人导航", "合成数据"]
---

# NavAble: A Large-Scale Dataset and Synthetic Data Generation Pipeline for Blind Navigation

发布面向盲人导航的无障碍关键物体数据集与3D合成数据流水线NavAble，并验证合成数据增益。

[阅读原文](https://arxiv.org/abs/2610.19330)

## 内容

arXiv:2610.19330v2 Announce Type: replace
Abstract: Reliable recognition of accessibility-critical objects (e.g., audible pedestrian signals, door-activation buttons, and handrails) is essential for assistive navigation technologies that support safe, independent mobility for blind and low-vision (BLV) users. Yet these categories are severely underrepresented in existing large-scale vision datasets, and the few datasets that include them suffer from limited class coverage, inconsistent annotations, and poor diversity. We introduce NavAble, a large-scale dataset spanning 11 accessibility-critical object classes, combining 36K curated open-source images with 5.5K newly collected, densely annotated real-world images. To extend scale and diversity, we develop a synthetic data generation pipeline that renders class-validated 3D assets across 37 environments under diverse styles and viewpoints, yielding over 450K frames with rich ground-truth annotations from 500 assets. The pipeline minimizes manual effort by combining automated web image crawling, VLM-based filtering, SAM 3D-based asset generation, and convenient camera trajectory configuration, enabling large-scale data generation at a diversity unattainable through manual collection. Experiments across seven segmentation architectures show that fine-tuning on the NavAble Dataset achieves up to 71.70% foreground mIoU on our held-out real-world test set, substantially outperforming state-of-the-art open-vocabulary zero-shot models (at most 26.07% foreground mIoU). Furthermore, adding synthetic data to real-only training improves five of the seven evaluated architectures by up to +7.19 foreground mIoU. Beyond benchmark evaluation, out-of-distribution validation on egocentric data from two mobility-assistive robots demonstrates relative transfer improvements. The dataset and pipeline are publicly available at https://guidedogrobot-navable.github.io.
