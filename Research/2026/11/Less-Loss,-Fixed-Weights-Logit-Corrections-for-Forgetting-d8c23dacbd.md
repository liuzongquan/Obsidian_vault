---
title: "Less Loss, Fixed Weights: Logit Corrections for Forgetting"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42000"
tags: ["灾难性遗忘", "logit校正", "微调副作用"]
---

# Less Loss, Fixed Weights: Logit Corrections for Forgetting

研究固定词表偏置与温度调整能否挽回微调导致的遗忘，最多恢复36%损失，多数真实损失无法弥补。

[阅读原文](https://arxiv.org/abs/2610.42000)

## 内容

arXiv:2610.42000v1 Announce Type: cross
Abstract: When a language model is fine-tuned to follow instructions, or further pretrained on a new subject, it often gets worse at predicting standard web text. This is known as "forgetting." We ask whether this loss can be undone by simple, fixed adjustments to the model's final token predictions. Across 14 pairs of base and derived models, from 1B to 7B parameters, we fitted a fixed bonus or penalty for each token (a vocabulary bias), alone or together with a temperature. On text held out from correction fitting, the largest top-4K bias recovery estimate is under 10%, with loss conditional on the retained vocabulary. Combining the bias with a temperature recovers up to 36%. Models further pretrained on math lose the most and recover almost nothing. Finally, in a controlled simulation where a model is damaged at random, with no planted bias or temperature change, the bias-plus-temperature fix still recovers 29%. Most of the real-model loss increase stays out of reach of our restricted fits.
