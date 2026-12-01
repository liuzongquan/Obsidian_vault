---
title: "Self-supervised behavior encoders rarely beat a training-free baseline"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24792"
tags: ["行为编码器", "无训练基线", "PCA"]
---

# Self-supervised behavior encoders rarely beat a training-free baseline

提出无需训练的姿态汇总基线，在五项基准上的表现多数超过七个自监督行为编码器。

[阅读原文](https://arxiv.org/abs/2611.24792)

## 内容

arXiv:2611.24792v3 Announce Type: replace
Abstract: Self-supervised encoders of animal and human pose are compared with one another, and rarely with simple summaries of the poses they encode. We propose such a summary that needs no training: each body's keypoints and velocities in its own frame, a small block on the nearest other animals, and statistics over windows from half a second to the whole clip, reduced by PCA. Under the standard protocol of frozen, size-matched representations read by a linear classifier, we compare it with seven encoders on five benchmarks spanning mice, flies and humans. It scores above hBehaveMAE and BAMS wherever they were run, with every paired gap surviving a Holm correction, and leads from about a tenth of the labels; only HiDRA, built for pairs of mice, beats it, on mouse pairs. Plain kinematic measurements in place of the keypoints widen the lead over hBehaveMAE. Two choices carry the baseline: the body's own frame and windows matched to the labels' time scale. On the real datasets, linear readouts recover about half as much motion from hBehaveMAE's embeddings as from the baseline.
