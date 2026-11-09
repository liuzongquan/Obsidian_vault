---
title: "AtariBench: Evaluating Spatiotemporal Reasoning of Vision-Language Models in Atari Gameplay"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08755"
tags: ["AtariBench", "时空推理", "VLM基准"]
---

# AtariBench: Evaluating Spatiotemporal Reasoning of Vision-Language Models in Atari Gameplay

发布覆盖20款Atari游戏的基准AtariBench评估VLM时空推理与顺序决策，揭示被动感知与主动决策间差距。

[阅读原文](https://arxiv.org/abs/2611.08755)

## 内容

arXiv:2611.08755v1 Announce Type: cross
Abstract: Vision-Language Models (VLMs) have achieved strong performance on static visual understanding benchmarks, yet their ability to act in dynamic environments remains less well understood. We introduce AtariBench, a controlled benchmark that evaluates VLMs across 20 Atari 2600 games, requiring models to make sequential decisions from high-temporal-resolution gameplay streams. By decoupling fast in-game dynamics from wall-clock inference speed, AtariBench focuses on whether models can perceive rapid visual state changes, reason over spatiotemporal dynamics, and ground actions in the current observation. Our experiments reveal substantial limitations in state-of-the-art VLMs: models often fail to infer object motion and direction, exhibit brittle sequential decision-making, and over-rely on textual interaction history despite newly appended visual feedback. We further introduce a separability analysis to identify which in-game scores provide reliable signals of model competence, and use the benchmark to study how memory design and prompting strategies affect performance. Overall, AtariBench exposes a persistent gap between passive visual perception and active decision-making, providing a lightweight and rigorous testbed for developing VLMs that can reason and act in dynamic environments.
