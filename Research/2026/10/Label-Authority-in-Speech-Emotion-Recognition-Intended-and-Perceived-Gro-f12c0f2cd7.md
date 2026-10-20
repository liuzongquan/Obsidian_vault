---
title: "Label Authority in Speech Emotion Recognition: Intended and Perceived Ground Truth in Emozionalmente"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26446"
tags: ["语音情感识别", "标签权威", "Emozionalmente"]
---

# Label Authority in Speech Emotion Recognition: Intended and Perceived Ground Truth in Emozionalmente

在Emozionalmente语料上比较表达标签、听众多数与投票分布三种标签权威，指出评估须说明所预测的对象。

[阅读原文](https://arxiv.org/abs/2610.26446)

## 内容

arXiv:2610.26446v1 Announce Type: cross
Abstract: Ground truth in Speech Emotion Recognition (SER) is often presented as a single categorical fact, yet an acted emotion and the emotion heard by listeners describe different aspects of the same recording. We examine this distinction in Emozionalmente, an acted Italian corpus that provides both an elicited production label and five listener judgements for every clip. Using frozen XLS-R, HuBERT, and WavLM representations with matched probes, we compare three label authorities: the expressed condition, the listeners' hard plurality, and their complete vote distribution. The results tell a consistent story. Recovering the expressed condition is easier than predicting a tie-broken listener plurality, but that gap compares two different questions rather than revealing a general loss of SER ability. As listener agreement weakens, the plurality becomes an increasingly brittle hard target. Training on the full vote distribution does not substantially change which class wins the model's hard decision, but it produces probability assignments that more closely follow the alternatives selected by listeners, especially for ambiguous clips. No authority therefore replaces the others. Expressed labels describe how speech was produced, pluralities provide an operational single-class decision, and vote distributions preserve perceptual uncertainty. For human-facing Internet of Sounds applications, evaluations should state which authority is being predicted, retain its aggregation rule and agreement information, and use distributional scores when disagreement is part of the target.
