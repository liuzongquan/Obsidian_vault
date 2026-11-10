---
title: "How Short Is Too Short? Length-Conditional Calibration and Abstention for Detecting AI-Generated Text"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10901"
tags: ["AI文本检测", "长度校准", "弃答规则"]
---

# How Short Is Too Short? Length-Conditional Calibration and Abstention for Detecting AI-Generated Text

给出文本检测阈值随长度变化的闭式关系，用保形p值把10-200词各长度假阳性率控制在5%。

[阅读原文](https://arxiv.org/abs/2611.10901)

## 内容

arXiv:2611.10901v1 Announce Type: new
Abstract: Detectors of AI-generated text are usually tuned and tested on passages of several hundred tokens, yet many real cases are short. We study score-based detection as a function of passage length. We give a closed form for how the false-positive rate of a threshold set on long text changes as length falls, and a formula for the number of tokens a detector needs to reach a target true-positive rate. We calibrate thresholds within length bins with conformal p-values, and we add a bin-level rule that abstains when the detector cannot be informative at that length. On synthetic scores the formulas agree with simulation, and binned calibration holds the false-positive rate at its nominal value at every length. On three zero-shot detectors (log-likelihood, log-rank, Binoculars), three corpora and two open-weight generators, binned calibration gives a mean false-positive rate of 5.0% in every detector-length cell from 10 to 200 tokens, averaged over 300 random document-level resplits. A single threshold set at 200 tokens gives 29% for Binoculars at 10 tokens and about 1% for log-likelihood, as the closed form predicts. No detector reaches an 80% true-positive rate, and the best, Binoculars at 200 tokens, reaches 59%, so the rule abstains in every cell at that floor and releases only the 200-token bins at floors of 0.3 and 0.5.
