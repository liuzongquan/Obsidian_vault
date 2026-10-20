---
title: "Beyond Next-Screen Prediction: The Decision Value of GUI World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24372"
tags: ["GUI世界模型", "DAR", "动作选择"]
---

# Beyond Next-Screen Prediction: The Decision Value of GUI World Models

研究GUI世界模型的决策价值，提出Direct Action Ranking在AndroidWorld提升任务成功率5.8-16.4点。

[阅读原文](https://arxiv.org/abs/2610.24372)

## 内容

arXiv:2610.24372v1 Announce Type: new
Abstract: GUI world models are increasingly used to improve action selection by predicting the consequences of candidate actions, but it is unclear how much of the resulting gain comes from prediction itself rather than from the evaluator that interprets those predictions. We study this attribution problem through controlled interventions on GUI action selection. With candidates and predictions held fixed, lookahead gains can change with how the prediction is presented to the evaluator, so end-to-end gains cannot be attributed to prediction alone. We then introduce Direct Action Ranking (DAR), which learns from reference actions to score candidates without generating future screens, and compare it with a prediction-augmented variant under matched supervision. Predicted successors add no detectable ranking signal once evaluation is learned directly. Without retraining, DAR improves AndroidWorld task success by 5.8--16.4 points across three proposers, outperforms world-model lookahead, and transfers zero-shot to unseen apps, where every prediction-conditioned configuration falls below proposer confidence. These results suggest that GUI world models should be evaluated by their decision value, the incremental action-selection value of their predictions beyond a strong direct evaluator, rather than by prediction fidelity or end-to-end lookahead gain alone.
