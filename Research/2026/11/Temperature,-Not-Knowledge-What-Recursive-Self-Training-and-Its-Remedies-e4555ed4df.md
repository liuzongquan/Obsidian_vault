---
title: "Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model's Confidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01059"
tags: ["自训练", "置信校准", "Qwen3-1.7B"]
---

# Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model's Confidence

五轮递归自训练实验显示准确率近似不变但置信度变尖，去除重复拟合可保持熵平稳。

[阅读原文](https://arxiv.org/abs/2611.01059)

## 内容

arXiv:2611.01059v1 Announce Type: new
Abstract: Recursive self-training can collapse language models, and many proposed remedies target overconfidence, yet their effects on confidence are rarely measured. We study a five-round self-training loop on Qwen3-1.7B, using three seeds per compared method, and distinguish confidence temperature (drift from a calibrated starting point) from discrimination (ranking correct answers above incorrect ones). Accuracy and overall discrimination remain nearly unchanged, but confidence sharpens and the most confident answers become less reliable. Matching predictive entropy to the calibrated starting model each round recalibrates nearly as well as label-based temperature fitting, at both 1.7B and 8B. Sharpening is not inherent to self-training: exact samples from a model's distribution have zero expected gradient. Instead, most drift comes from fitting each generated answer twice, with top-p truncation contributing the rest; removing both keeps entropy on generated outputs flat. Remedies affect the two properties differently: truncated cross-entropy, an entropy bonus, and single-pass training preserve temperature without improving discrimination, while focal loss and multi-sample targets improve discrimination but cause underconfidence. Reference-data mixing also overshoots. Pairing a ranking-improving loss with label-free recalibration achieves both.
