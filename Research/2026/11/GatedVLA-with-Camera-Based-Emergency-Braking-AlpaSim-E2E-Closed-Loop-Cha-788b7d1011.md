---
title: "GatedVLA with Camera-Based Emergency Braking: AlpaSim E2E Closed Loop Challenge Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01663"
tags: ["GatedVLA", "Qwen-Drive", "紧急制动"]
---

# GatedVLA with Camera-Based Emergency Braking: AlpaSim E2E Closed Loop Challenge Technical Report

论文报告AlpaSim闭环挑战方案GatedVLA，视觉掩码与规则AEB使平均场景分从0.479升至0.599，责任碰撞场景由34降至11。

[阅读原文](https://arxiv.org/abs/2611.01663)

## 内容

arXiv:2611.01663v1 Announce Type: new
Abstract: This report presents GatedVLA, our entry for the Physical AI AV (PAI-AV) track. Our learned vision-language-action (VLA) policy pairs the driving-pretrained Qwen-Drive-1.0-4B vision-language model with a layer-wise flow-matching action expert that outputs a 2.5 s horizon of acceleration and curvature controls, augmented with a soft visual mask applied to the expert's cross-attention. Compared to an identically trained baseline, the masked policy achieves comparable overall open-loop error while reducing error on left turns. In local closed-loop evaluation across the same 150 scenes (two rollouts per scene), the visual mask increases the mean scene score from 0.479 to 0.517 (paired difference +0.038, 95% bootstrap CI [-0.018, +0.093], wins/losses 37/26, sign test p = 0.21). Incorporating a rule-based automatic emergency braking (AEB) module at deployment further increases the mean score to 0.599 (+0.082, CI [+0.023, +0.143]) and reduces the mean number of scenes with at-fault collisions from 34.0 to 11.0.
