---
title: "CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04148"
tags: ["CrossIRT", "Agent基准", "IRT"]
---

# CrossIRT: From Fragmented Agent Leaderboards to Transferable Process Signals

提出CrossIRT框架，用项目反应理论跨7个Agent基准评估48个模型，发现过程指标跨基准迁移弱。

[阅读原文](https://arxiv.org/abs/2612.04148)

## 内容

arXiv:2612.04148v1 Announce Type: new
Abstract: The rapid growth of agent benchmarks has produced increasingly fragmented leaderboards, raising a central measurement question: which benchmark signals reflect only task-specific competence, and which remain informative across evaluation regimes? We introduce CrossIRT, an Item Response Theory (IRT) framework that evaluates benchmark signals through two complementary criteria: local criterion validity and cross-benchmark predictive validity. Models act as respondents linking otherwise heterogeneous benchmark forms, enabling a unified audit of final outcomes and process representations. We apply CrossIRT to 48 models from 13 model families across seven heterogeneous agent benchmarks. Final-score rankings vary sharply across benchmarks, and benchmark-native process metrics, while strongly informative within their original benchmarks, transfer only weakly across them. We then reconstruct finer process observations from trajectories and scoring artifacts already collected by these benchmarks, without generating additional agent rollouts. This rollout-free, benchmark-aware decomposition preserves local outcome relevance while recovering substantially stronger shared and transferable process structure. Learned-IRT and control analyses further show that the gain comes from grounded process construction rather than indiscriminately adding intermediate features. These findings establish cross-benchmark signal transfer as an explicit measurement objective and highlight agent trajectories as an underused resource for building more connected and informative evaluation systems.
