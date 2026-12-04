---
title: "Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05740"
tags: ["共形预测", "真实域移", "分割校准"]
---

# Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift

发现合成损坏低估真实域移下逐类共形覆盖失败，提出用其他真实域加约20张目标图校准。

[阅读原文](https://arxiv.org/abs/2612.05740)

## 内容

arXiv:2612.05740v1 Announce Type: new
Abstract: Class-wise conformal prediction promises that a segmentation model's prediction sets contain the true class with a chosen probability for every class. The promise assumes that test images resemble the calibration images, and its robustness is usually checked with synthetic corruptions such as noise, blur or simulated fog. We ask whether such checks predict real shift, such as adverse weather, night and new countries, across convolutional and transformer models. They do not. Under real shift, coverage collapses for some classes while average coverage still looks acceptable, and at the same per-image error rate real shift costs far more class-wise coverage than synthetic corruption. Most of the extra error is a change in which classes the model confuses, often over whole regions, and it follows new scene content rather than image degradation. This points to a simple repair: calibrating on other real domains plus about twenty labelled target images brings class-wise coverage to within about three points of its target at the set size of an oracle. A one-sided bound explains what remains, and no assumption-free method can do much better with so few labels. The failure and the repair carry over to aerial land-cover images.
