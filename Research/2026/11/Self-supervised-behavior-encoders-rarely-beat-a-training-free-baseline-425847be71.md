---
title: "Self-supervised behavior encoders rarely beat a training-free baseline"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24792"
tags: ["行为编码器", "免训练基线", "姿态统计"]
---

# Self-supervised behavior encoders rarely beat a training-free baseline

研究表明自监督动物与人体姿态编码器在五项基准上多不及免训练的简单运动学统计基线。

[阅读原文](https://arxiv.org/abs/2611.24792)

## 内容

arXiv:2611.24792v2 Announce Type: replace
Abstract: Self-supervised encoders of animal and human pose are compared with one another, and rarely with simple summaries of the poses they encode. We propose such a summary that needs no training and no knowledge of the species: each body's keypoints and velocities in its own frame, a small block on the nearest other animals, and the mean, spread and histogram of every number over windows from half a second to the whole clip, reduced by PCA. We compare it with seven encoders on five benchmarks under the standard protocol: frozen representations of equal size, read by a linear classifier. It matches or beats hBehaveMAE and BAMS, the encoders pretrained on each benchmark, on all five: behaviors of mouse pairs and of human motion capture, the movements of a simulated basketball player, the strain and lighting of mouse triplets and group-level traits of flies. It leads hBehaveMAE from about a tenth of the labels. A few dozen plain kinematic measurements in place of the keypoints widen the lead over hBehaveMAE to 3.4 to 5.6 points. With all labels only HiDRA, a forecaster built for pairs of mice, beats the baseline, on mouse pairs; it trails on mouse triplets and cannot run on flies or humans. Two choices carry the baseline, the body's own frame and windows of seconds, and readouts of the frozen embeddings show what the encoders miss: they keep where body parts are, but little of how they move over seconds.
