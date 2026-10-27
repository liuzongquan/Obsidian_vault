---
title: "Reinforcement Learning for Adaptive Crowd Flow Control Using Dynamic Barriers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34163"
tags: ["人群管控", "SAC", "仿真"]
---

# Reinforcement Learning for Adaptive Crowd Flow Control Using Dynamic Barriers

用Soft Actor-Critic在仿真中学习动态护栏布局，在未见过人流规模下减少行人停顿并维持流量调节。

[阅读原文](https://arxiv.org/abs/2610.34163)

## 内容

arXiv:2610.34163v1 Announce Type: new
Abstract: Crowd barriers are widely used to regulate pedestrian movement during large public events such as pilgrimages. However, fixed barrier layouts often create unnecessary stopping and local congestion even when they successfully control the overall crowd flow. Finding better barrier configurations is difficult because there is no dataset that provides the best barrier placement for a given crowd scene. We address this challenge by introducing a simulation-driven reinforcement learning framework that learns barrier configurations without requiring labelled training data. Starting from a segmented crowd scene, we construct a realistic simulation environment that reproduces the observed pedestrian distribution. This environment is then used to train a Soft Actor-Critic (SAC) agent that continuously adjusts barrier positions to improve pedestrian movement. Unlike supervised approaches the proposed framework allows the agent to explore barrier configurations that have never been observed in real data. We evaluate the learned policy under unseen numbers of pedestrians. The learned policy consistently outperforms the existing manually designed barrier configuration by reducing pedestrian stops while maintaining effective flow regulation. These results demonstrate that combining computer vision crowd simulation and reinforcement learning provides an effective framework for optimizing crowd control infrastructure.
