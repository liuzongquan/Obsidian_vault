---
title: "SCOUT: Spending a Foundation Model Where Tissue Detection Fails"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24366"
tags: ["SCOUT", "病理基础模型", "组织检测"]
---

# SCOUT: Spending a Foundation Model Where Tissue Detection Fails

仅在廉价检测器高风险区域调用冻结病理基础模型，SCOUT失败率降至18.6%。

[阅读原文](https://arxiv.org/abs/2611.24366)

## 内容

arXiv:2611.24366v2 Announce Type: replace
Abstract: Tissue detection is the first step of almost every whole-slide image analysis, and its errors pass silently downstream. Released detectors are judged by mean overlap with manual masks, which can hide missed pale tissue or fragments. We asked how often their masks need correction, and whether running a pathology foundation model only where a cheap detector is likely wrong makes detection more reliable on unseen sources. On the public Tissues with Issues benchmark we compared, under an operational correction criterion, five released detectors (threshold and post-processing tuned on development data), a U-Net trained on the same masks, and SCOUT. SCOUT sends the thumbnail windows that a small audit network ranks riskiest to a frozen foundation model, fuses by consensus, and flags slides with a calibrated score. We held out each of five sources in turn and tested ten external slides. Even after tuning, released detectors failed on 29.2-94.7% of the case groups, mostly by missing immunohistochemistry tissue. SCOUT failed on 18.6%, like the U-Net (19.5%). On held-out sources SCOUT failed on 28.0%, the U-Net on 38.3% and the re-tuned HEST on 29.9%; both comparisons hinged on one source. On external slides, HEST failed 9 of 10, SCOUT 1. The review flag caught 61.9% of the failed case groups. Released tissue detectors need correction far more often than their overlap suggests. Training on target-convention masks removes most failures on familiar sources. With one configuration, SCOUT had the lowest failure rate, alone or tied, on familiar, held-out and external slides; it flags slides for review and is released as a verified, pip-installable package.
