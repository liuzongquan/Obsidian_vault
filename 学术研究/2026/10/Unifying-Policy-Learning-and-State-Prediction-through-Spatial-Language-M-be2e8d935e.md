---
title: "Unifying Policy Learning and State Prediction through Spatial Language Modeling"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12172"
tags: ["空间语言建模", "动作生成", "状态预测"]
---

# Unifying Policy Learning and State Prediction through Spatial Language Modeling

提出空间语言建模，用离散坐标与语义token统一策略学习和状态预测，在Push-T与真机验证。

[阅读原文](https://arxiv.org/abs/2610.12172)

## 内容

arXiv:2610.12172v1 Announce Type: cross
Abstract: Learning how actions change scene geometry can provide complementary supervision for goal-directed manipulation. We introduce Spatial Language Modeling, which represents scene contours, goals, action targets, and future states with a shared vocabulary of discrete coordinates and semantic tokens. A task-specific grammar organizes these elements into spatial sequences, allowing one autoregressive Transformer to learn action generation and action-conditioned state prediction through a common next-token objective. We train the model from scratch using random-play transition pretraining followed by joint action and state training on expert demonstrations. During pretraining, recorded action coordinates condition subsequent state predictions and are excluded from the prediction loss. During control, the model decodes only executable action targets and updates its history with newly observed states. We evaluate the approach on Push-T in simulation and on a real robot. The model achieves competitive simulation performance and higher task success and target coverage than the evaluated real-robot policy baselines. Training ablations show improved control with joint action and state sequences, with further gains from random-play pretraining. Given supplied action trajectories, the same model also predicts successive scene states, capturing the geometric effects of pushing.
