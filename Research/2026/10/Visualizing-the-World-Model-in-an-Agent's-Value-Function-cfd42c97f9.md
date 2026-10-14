---
title: "Visualizing the World Model in an Agent's Value Function"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14186"
tags: ["PPO", "价值函数", "世界模型"]
---

# Visualizing the World Model in an Agent's Value Function

论文用反事实干预可视化PPO智能体的价值函数，发现其自发学到钻石可采集、食水影响健康等Crafter环境规则。

[阅读原文](https://arxiv.org/abs/2610.14186)

## 内容

arXiv:2610.14186v1 Announce Type: new
Abstract: Could model-free reinforcement learning algorithms actually be learning a model of the environment? In this work, we apply counterfactual interventions which hold everything about a state fixed, besides a targeted change, to explore if the value function of a Proximal Policy Optimization agent forms a world model of the Crafter environment. Despite only being trained to optimize reward, we discover that the value function learns concepts such as the rules governing when a diamond is collectible, water and food having an impact on health, heuristics regarding inventory, and more. Finally, we discuss the safety implications of our visualizations and some shortcomings of current reinforcement learning agents that will prevent us from building truly advanced machine intelligence.
