---
title: "Offline Approximate Value Iteration: A Reinforcement Learning Approach for Satellite Constellation Deployment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02809"
tags: ["近似值迭代", "卫星星座", "动作剪枝"]
---

# Offline Approximate Value Iteration: A Reinforcement Learning Approach for Satellite Constellation Deployment

用离线近似值迭代求解Walker星座部署MDP，以线性函数逼近和动作剪枝降低成本与部署时间。

[阅读原文](https://arxiv.org/abs/2611.02809)

## 内容

arXiv:2611.02809v1 Announce Type: new
Abstract: This paper introduces a reinforcement learning-based approximate dynamic programming approach to optimize the deployment of Walker-type satellite constellations under uncertainties, including launch failures and satellite malfunctions. We formulate the problem as a Markov Decision Process that incorporates low-injection orbit launches, continuous low-thrust orbit raising, and variable satellite loads. We adopt the offline approximate value iteration solution method, using linear function approximation with basis functions and action pruning strategies to substantially reduce the computational and memory requirements for finding optimal decision policies. Preliminary results demonstrate convergence to policies with low expected costs and deployment times, both of which are lower than those of a rolling-horizon baseline, showcasing a novel application of approximate dynamic programming in space logistics.
