---
title: "SRL-MPC: Shape-Aware Reinforcement Learned Model Predictive Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.21175"
tags: ["SRL-MPC", "形状感知", "MPC"]
---

# SRL-MPC: Shape-Aware Reinforcement Learned Model Predictive Control

提出SRL-MPC结合强化学习与模型预测控制，实现异构形状人群中的形状感知导航。

[阅读原文](https://arxiv.org/abs/2608.21175)

## 内容

arXiv:2608.21175v2 Announce Type: replace-cross
Abstract: Safe and efficient shape-aware navigation in heterogeneous crowds and robot fleets remains challenging. Traditional approaches often assume homogeneous robots, sparse workspaces, simplified geometry, offline computation, or handcrafted parameters to make the problem tractable, which limits their deployment in dense crowd scenarios. Toward this end, we propose Shape-Aware Reinforcement Learned Model Predictive Control (\textbf{SRL-MPC}), a method for efficient and adaptive navigation in crowds with heterogeneous shapes using explicit footprint models. To encourage shape-aware collision avoidance, we formulate high-order control barrier function (HOCBF) constraints from geometric separation features (GSFs) based on support function transformation. A reinforcement learning (RL) framework then learns a neural policy that reads GSFs and outputs real-time MPC parameter updates, enabling the MPC solver to adapt to neighboring crowd geometries. The key advantage of SRL-MPC is that it retains the explicit geometric and kinematic structure and generalizability of MPC while integrating the adaptability and intelligence of RL. Experiments in randomized crowd scenarios, out-of-distribution settings, and real-robot trials evaluate the performance of SRL-MPC. The results show dramatically improved success rates in dense scenarios through our combination of learned parameter adaptation and shape-aware HOCBF residual penalties. Project website: https://hku-sail.github.io/srl\_mpc
