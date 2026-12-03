---
title: "Anatomical Redundancy as a Label-Free Signal for Calibrating Mammography AI Across Sites"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04196"
tags: ["乳腺钼靶", "置信度校准", "域偏移"]
---

# Anatomical Redundancy as a Label-Free Signal for Calibrating Mammography AI Across Sites

利用同侧双视角评分差构造无标签重标定cDMT，在七种真实域偏移下均改善乳腺AI校准且不改排序。

[阅读原文](https://arxiv.org/abs/2612.04196)

## 内容

arXiv:2612.04196v1 Announce Type: new
Abstract: Mammography AI can rank cases well after a change in scanner, image processing or screening programme, yet its predicted cancer risks become miscalibrated, and recalibration normally needs years of follow-up. Every screening examination carries a label-free signal for it. Each breast is imaged in craniocaudal and mediolateral-oblique views, and when a new domain makes scores more extreme, the gap between a breast's two scores grows by the same factor. Centered Disagreement-Matched Temperature (cDMT) turns this gap into one rescaling factor that corrects confidence without changing case ranking. We prove that, under stated assumptions, cDMT recovers the true change in score scale and, unlike matching the spread of scores, is unaffected by breast-specific effects. cDMT-Bi adds a comparison with the opposite breast. Across seven real shifts (47 runs), cDMT improved calibration in every domain, and cDMT-Bi gave the best calibration and significantly better detection than cDMT, without target labels or retraining.
