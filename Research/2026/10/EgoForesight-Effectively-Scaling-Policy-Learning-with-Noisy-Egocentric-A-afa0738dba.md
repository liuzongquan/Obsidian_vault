---
title: "EgoForesight: Effectively Scaling Policy Learning with Noisy Egocentric Actions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31845"
tags: ["EgoForesight", "VLA", "自我中心视频"]
---

# EgoForesight: Effectively Scaling Policy Learning with Noisy Egocentric Actions

EgoForesight用可靠性条件化与特权未来表示蒸馏，从噪声自我中心动作中扩展策略学习，开环MSE降20.5%。

[阅读原文](https://arxiv.org/abs/2610.31845)

## 内容

arXiv:2610.31845v1 Announce Type: cross
Abstract: Scaling policy learning requires broad experience and reliable supervision. Robot demonstrations provide high-quality trajectory supervision but are costly to collect. Egocentric videos broaden task and environment coverage, yet motion reconstruction and retargeting introduce noisy action labels. To address this challenge, we introduce EgoForesight, a vision-language-action framework that learns jointly from both sources by reducing the influence of unreliable action labels and exploiting demonstrated outcomes as complementary supervision. A joint vision-action flow couples future visual representation prediction with action generation, unifying reliability-aware action learning with outcome-informed representation transfer. Specifically, reliability-conditioned corruption allocates action supervision across noise levels according to source reliability, while reliability-weighted regression regulates each source's contribution. Complementing this treatment of noisy labels, privileged-future representation distillation draws supervision from demonstrated outcomes. An exponential-moving-average teacher observes the current scene and clean future to encode action-relevant structure from the resulting scene change. Its deeper representations supervise an earlier student layer receiving a corrupted future, providing outcome-informed structure beyond noisy action annotations. Together, these mechanisms support effective scaling with noisy egocentric actions. Over the tested range, EgoForesight exhibits steeper scaling slopes than the baseline, reducing real-world open-loop action MSE by 20.5% and improving RoboCasa few-shot success by 8.1 percentage points at 30,000 hours of pretraining data. After post-training, it also achieves strong absolute performance in both simulated and real-world dexterous manipulation.
