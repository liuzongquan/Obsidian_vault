---
title: "HiT: Human Inertial Transformer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36562"
tags: ["HiT", "IMU", "动作描述"]
---

# HiT: Human Inertial Transformer

HiT从任意IMU子集估计全身姿态并用自然语言描述动作，无需标定且零样本识别精度大幅提升。

[阅读原文](https://arxiv.org/abs/2611.36562)

## 内容

arXiv:2611.36562v2 Announce Type: replace
Abstract: Inertial sensors in glasses, watches, and phones observe human motion all day, yet existing models either estimate pose from a fixed, calibrated sensor setup or map the signals directly to activity labels and text without an explicit model of the body. We present HiT (Human Inertial Transformer), a unified model that estimates full-body pose from any subset of body-worn IMUs and describes the observed motion in natural language without calibration or sensor placement knowledge. We first train HiT on real-world motion capture to estimate pose and the placement of every sensor, then freeze it and output language from it with a language head supervised jointly by activity labels, narration alignment, and captioning. Trained only on Nymeria, HiT raises zero-shot activity recognition accuracy across ten unseen datasets from 43.9% (AnyMo) to 65.1%, improves IMU-text retrieval MRR 1.8- to 2.2-fold on the full Nymeria test pool and on zero-shot Ego-Exo4D, and raises captioning BLEU-4 from 6.5 to 11.0. Without T-pose calibration and without knowing the sensor sites, its pose estimates are competitive with calibrated methods across datasets, more accurate than IMU4D zero-shot on IMUPoser and DIP-IMU; it also recognizes the body segment of 93.6% of the sensors on unseen sequences. The code and model will be released. Project page: https://spice-lab.org/projects/HiT/
