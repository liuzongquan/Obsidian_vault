---
title: "Seen but Not Connected: Recovering Vessel Trees Below the Threshold"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38115"
tags: ["RIDGER", "血管分割", "到达率"]
---

# Seen but Not Connected: Recovering Vessel Trees Below the Threshold

沿概率图脊线延展0.5阈值掩码，无需重训即将远端血管到达率从77%提至91%（冠脉）。

[阅读原文](https://arxiv.org/abs/2611.38115)

## 内容

arXiv:2611.38115v1 Announce Type: cross
Abstract: Current segmentation networks reconstruct the distal branches of vessel trees incompletely. To improve completeness, existing methods train the network with topology-aware losses, or track and repair vessels after segmentation. Either way, the network output still passes a fixed threshold, usually 0.5, which ignores true vessels that the map may hold at low probability. A lower threshold keeps them but thickens existing vessels. We propose RIDGER (RIDGE Rooting), which extends the 0.5 mask along the trend of the probability map instead of lowering the threshold. RIDGER first finds vessel ridges in the map, which are the lines of locally highest probability, and keeps the long, confident ridges that join the mask as centrelines. RIDGER then estimates the vessel thickness adaptively: from the 0.5 mask for the proximal vessels and from the probability profile across the vessel for the distal ones. On the other hand, the commonly used metric, Dice, barely drops when the distal vessels are reconstructed incompletely. To indicate the performance of distal vessel reconstruction, we propose a new metric, the reaching rate (R). R is the ratio of the length that the mask covers and connects to the root to the full length of the last 20 mm of each reference branch. When the proposed method, RIDGER, replaces nnU-Net's 0.5 threshold, the metric R rises from 77% to 91% (coronary) and from 80% to 96% (pulmonary), without retraining the network.
