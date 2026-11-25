---
title: "Temporal Conditioning for Human Behavioral Cloning in Chess"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33106"
tags: ["行为克隆", "国际象棋", "时间条件"]
---

# Temporal Conditioning for Human Behavioral Cloning in Chess

为Chessformer式架构加入时钟与时限等时间条件token，整体准确率小幅提升，但在时间压力场景显著改善并与人类棋力下降更一致。

[阅读原文](https://arxiv.org/abs/2611.33106)

## 内容

arXiv:2611.33106v1 Announce Type: new
Abstract: Behavioral cloning models in chess typically predict human moves from board states while ignoring temporal inputs such as the remaining clock. However, time pressure is a major determinant of human decision-making quality, and temporal state is a missing dimension of human behavioral modeling. This paper introduces a time-aware transformer that extends a Chessformer-style architecture with learned temporal conditioning tokens encoding player clock state, time control, and recent tempo, together with behavioral heads for thinking time and resignation. The model is trained on large-scale online chess data and evaluated against time-agnostic baselines and the state of the art. Results show that temporal conditioning yields modest overall accuracy improvements but substantially stronger gains under time pressure. Beyond move choice, it also produces more accurate thinking-time and resignation predictions. More importantly, the model better matches human move-quality degradation in critical time regimes, reducing the systematic over-strength observed in time-agnostic behavioral cloning models. These results suggest that temporal state is a previously underutilized but important signal for human behavioral cloning in chess.
