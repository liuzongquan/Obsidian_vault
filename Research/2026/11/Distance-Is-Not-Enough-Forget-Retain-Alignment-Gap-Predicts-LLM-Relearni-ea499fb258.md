---
title: "Distance Is Not Enough: Forget-Retain Alignment Gap Predicts LLM Relearning Robustness"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.25429"
tags: ["FRAG", "机器遗忘", "重学习鲁棒性"]
---

# Distance Is Not Enough: Forget-Retain Alignment Gap Predicts LLM Relearning Robustness

提出免训练指标“遗忘-保留对齐差距”预测大模型遗忘鲁棒性，并基于该原则设计遗忘-保留剪枝以提升抗重学习能力。

[阅读原文](https://arxiv.org/abs/2608.25429)

## 内容

arXiv:2608.25429v2 Announce Type: replace
Abstract: Machine unlearning aims to make a model forget specific data, yet unlearned LLMs often fail to stay unlearned: brief fine-tuning can revive removed knowledge. Existing robustness predictors rely on global weight-space displacement, but distance alone can be misleading when random or destructive updates collapse performance. We argue that relearning robustness depends on update structure: robust unlearning should affect forget-critical weights while sparing retain-critical ones. We introduce the Forget-Retain Alignment Gap (FRAG), a training-free predictor that scores an update's forget-retain alignment without running a relearning attack, and separates selective from dense updates more reliably than global distance. Building on the forget-critical, retain-sparing principle, Forget-Retain Pruning (FRP) improves relearning robustness. Our results suggest that weight selectivity better explains robustness than distance alone. Code is available at https://github.com/Yi1-Chen/FRAG.
