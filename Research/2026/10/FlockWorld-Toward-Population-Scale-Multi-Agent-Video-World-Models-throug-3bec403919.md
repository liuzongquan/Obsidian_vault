---
title: "FlockWorld: Toward Population-Scale Multi-Agent Video World Models through Artificial Life Simulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34564"
tags: ["FlockWorld", "多智能体", "视频世界模型"]
---

# FlockWorld: Toward Population-Scale Multi-Agent Video World Models through Artificial Life Simulation

提出基于Boids的人工生命环境FlockWorld及FlockDiT，联合生成多智能体同步第一视角视频。

[阅读原文](https://arxiv.org/abs/2610.34564)

## 内容

arXiv:2610.34564v1 Announce Type: new
Abstract: Most action-conditioned video world models remain limited to a single player, while existing multiplayer models support only small, fixed groups of agents. We introduce FlockWorld, an artificial-life environment built on Reynolds's Boids algorithm for studying population-scale multi-agent video world models. Specifically, FlockWorld renders synchronized egocentric crops, assigns distinct colors to preserve camera-agent identity across views, exposes rule-derived accelerations as actions, and lets the number of camera agents be configured independently of the size of the surrounding population. We further introduce FlockDiT, an action-conditioned latent diffusion transformer trained with flow matching on FlockWorld data to jointly generate synchronized egocentric videos for multiple agents. Our results suggest that joint generation benefits agent detection at density-matched settings and that diffusion forcing improves rollout fidelity. Together, FlockWorld and FlockDiT provide a controlled testbed for multi-agent video generation.
