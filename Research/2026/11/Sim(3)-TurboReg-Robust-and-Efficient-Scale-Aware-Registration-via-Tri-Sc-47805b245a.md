---
title: "Sim(3)-TurboReg: Robust and Efficient Scale-Aware Registration via Tri-Scale Consistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14135"
tags: ["TurboReg", "Sim3配准", "三尺度一致"]
---

# Sim(3)-TurboReg: Robust and Efficient Scale-Aware Registration via Tri-Scale Consistency

提出Sim(3)-TurboReg，用三尺度一致性做尺度感知配准，90%外点下延迟降92.5%。

[阅读原文](https://arxiv.org/abs/2611.14135)

## 内容

arXiv:2611.14135v1 Announce Type: new
Abstract: Feed-forward 3D foundation models recover geometry at high fidelity, yet inference memory constraints keep them from processing long sequences natively. Current streaming systems work around this limit with sliding-window chunking, which introduces severe monocular scale ambiguity. Resolving this ambiguity requires Sim(3) registration that stays accurate and efficient under outlier contamination. We introduce Sim(3)-TurboReg, which reformulates the compatibility graph construction of TurboReg by replacing absolute distance constraints with a strict Tri-Scale Consistency (TSC) criterion. Our analysis shows that TSC suppresses both mismatching and coordinate-distortion outliers. We integrate the resulting solver into existing streaming systems and obtain high-fidelity, kilometer-scale reconstruction for feed-forward models. On controlled unknown-scale registration at 90% outliers, ours matches RANSAC accuracy with 92.5% lower median latency. In DA3-Streaming on KITTI, ours improves mean ATE RMSE by 22.2% and reduces mean end-to-end time by 16.6%. Code: https://github.com/ivan-zzj/Sim3-TurboReg
