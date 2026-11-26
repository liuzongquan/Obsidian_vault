---
title: "Unsupervised Detection of Underground Tunnels in Ground-Penetrating Radar Using Depth-Restricted Reconstruction Scoring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.04882"
tags: ["探地雷达", "无监督检测", "自编码器"]
---

# Unsupervised Detection of Underground Tunnels in Ground-Penetrating Radar Using Depth-Restricted Reconstruction Scoring

用卷积自编码器学习场地正常地面，按隧道可能埋深带内最大重建误差打分，在实测雷达数据上AUC达0.994。

[阅读原文](https://arxiv.org/abs/2607.04882)

## 内容

arXiv:2607.04882v2 Announce Type: replace
Abstract: Hand-dug tunnels that reach buried pipelines from below are hard to find before they are used, and too rare to train a supervised detector. The engineering application of this work is detecting such tunnels in ground-penetrating radar surveys of a monitored site. The contribution in artificial intelligence is a detection scheme that needs no tunnel examples: a convolutional autoencoder learns the site's normal ground from surveys recorded before any tunnel exists, later survey windows are scored by their largest reconstruction errors within the travel-time band where a tunnel can lie, and evaluation holds out whole survey lines. On field data from a tunnel hand-dug for this study (0.6 m wide, 1 m high, roof 0.9-1.4 m deep) and surveyed repeatedly with a 250-megahertz radar in dry and wet conditions, the detector reaches an area under the receiver operating characteristic curve of 0.994 and an F1 score of 0.972 on 1,600 test windows and flags all 29 tunnel crossings. Restricting the score to the depth band improves all six detectors tested and, with a quarter of the training data, outperforms whole-window scoring trained on all of it; the best rule for the same band without learning misses 9 of the 29 crossings. On two unseen plots, false alarms stay at 1.6% on comparable ground but reach 9.3% on irrigated soil; recalibrating the threshold on a fifth of that plot's lines lowers them to 4.2%, retraining brings no significant further reduction, and models trained there alone still detect the original tunnel.
