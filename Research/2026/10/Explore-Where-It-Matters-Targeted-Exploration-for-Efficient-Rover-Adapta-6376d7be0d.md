---
title: "Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38657"
tags: ["TERRA", "巡视器适应", "在线适应"]
---

# Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation

提出TERRA在线适应框架，引导探索奖励相关误差，ERNEST巡视器3-5次试验恢复主动悬架行走。

[阅读原文](https://arxiv.org/abs/2610.38657)

## 内容

arXiv:2610.38657v1 Announce Type: cross
Abstract: Future planetary rovers will traverse steep, deformable terrain where slip, sinkage, and terrain deformation can threaten mobility. Although simulation can capture some wheel-soil effects, unmodeled deformable-terrain phenomena create sim-to-real gaps requiring deployment-time adaptation. Yet, rover operations leave little room for extensive trial-and-error. We introduce TERRA (Targeted Exploration for Reward-Relevant Adaptation), an online adaptation framework that efficiently seeks deployment data exposing task-relevant model errors and corrects them. TERRA adapts a simulation-trained world model with a reward-weighted prediction loss and trains a loss predictor to estimate where future performance-relevant errors are likely to occur, using this signal to guide exploration during MPC. In simulation, TERRA reaches approximately 90% slope-climbing success within five trials under severe out-of-distribution pretraining conditions, outperforming exploration baselines in reward, completion time, and energy to first success. On the ERNEST rover, TERRA recovers coordinated active-suspension locomotion on a deformable Mars-simulant slope within three to five real-world trials. Project website: https://terra-explore.github.io
