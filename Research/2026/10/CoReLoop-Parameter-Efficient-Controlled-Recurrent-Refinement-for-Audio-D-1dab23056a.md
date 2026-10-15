---
title: "CoReLoop: Parameter-Efficient Controlled Recurrent Refinement for Audio Deepfake Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.19818"
tags: ["CoReLoop", "音频深伪", "LoRA"]
---

# CoReLoop: Parameter-Efficient Controlled Recurrent Refinement for Audio Deepfake Detection

提出CoReLoop，用循环特定LoRA做受控递归精修提升音频深伪检测泛化，EER从4.85%降至3.74%。

[阅读原文](https://arxiv.org/abs/2609.19818)

## 内容

arXiv:2609.19818v3 Announce Type: replace-cross
Abstract: Audio deepfake detectors are expected to remain robust to diverse attacks, datasets, and recording conditions, yet collecting training data that cover every future condition is impractical. We investigate whether an already-trained SSL-based detector can improve its generalization through additional recurrent computation, without introducing new training data or updating its original parameters. Directly feeding the encoder output back as its next input, however, severely degrades detection, revealing a mismatch between the representations produced and consumed by a model trained for single-pass inference. We therefore propose CoReLoop, which enables controlled recurrent refinement through loop-specific LoRA and lightweight modules that adapt recurrent inputs, regulate state updates, and align refined representations with the frozen classifier. Across 14 diverse test sets, CoReLoop improves pooled EER across 3-, 6-, 12-, and 24-layer encoders; on the 24-layer model, two-pass refinement reduces EER from 4.85% to 3.74% while training only approximately 11M of 598M parameters. An optional halting head further selects refinement depth per utterance, achieving 3.73% EER with an average of 1.18 passes. Analysis shows that later-pass saturation coincides with smaller applied updates and nearly balanced corrections and regressions, while the recurrent state continues to change.
