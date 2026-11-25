---
title: "EEG-Jev: A Unified Single-Pass Decision Model for EEG"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31875"
tags: ["EEG-Jev", "单次前向", "决策建模"]
---

# EEG-Jev: A Unified Single-Pass Decision Model for EEG

提出统一单次前向EEG决策模型，输出CHOICE、NOUL、SCORE三类读数，并在35个公开数据源验证。

[阅读原文](https://arxiv.org/abs/2611.31875)

## 内容

arXiv:2611.31875v1 Announce Type: cross
Abstract: EEG analysis spans choosing alternatives, judging statements, and rating ordered attributes, requiring calibratable probabilities with explicit meaning. We present EEG-Jev, a unified single-pass decision model for EEG. Given an EEG window, a question and an answer specification, one forward pass returns a typed readout: CHOICE gives a candidate distribution, NOUL a proposition probability, and SCORE an ordered-level distribution and expectation. One checkpoint is trained jointly and evaluated once on held-out splits of 35 public sources. Core raw outputs reach 54.08% balanced accuracy on Stieger2021 motor imagery, 70.45% on Sleep-EDF-SC sleep staging, 72.11% per window at threshold 0.5 on CHB-MIT seizure detection with 0.825 AUROC, and 1.700 MAE on 0-10 ds005292 pain ratings. Prior correction and temperature scaling lower negative log-likelihood from 0.766 to 0.606 on Sleep-EDF-SC and 0.166 to 0.019 on CHB-MIT, while direct readout cuts batch-1 latency from 122.43 to 63.11 ms (1.94-fold) against a matched-backbone generative comparator. Interactive demonstration and aggregate results: https://neuroimglab.github.io/EEG-Jev/.
