---
title: "GazeFlow: From Human Gaze Behavior to Generative Egocentric Gaze Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38519"
tags: ["GazeFlow", "注视预测", "流匹配"]
---

# GazeFlow: From Human Gaze Behavior to Generative Egocentric Gaze Prediction

用条件流匹配建模第一视角注视轨迹联合分布，融合自底向上视觉特征与自顶向下任务信息，逐帧指标达SOTA。

[阅读原文](https://arxiv.org/abs/2609.38519)

## 内容

arXiv:2609.38519v2 Announce Type: replace
Abstract: Egocentric gaze prediction enables many downstream applications but remains challenging, as human gaze is inherently stochastic. This stochasticity is constrained by structured temporal dynamics alternating between fixations and saccades, top-down influences from tasks, and bottom-up visual saliency. Based on this observation, we introduce GazeFlow, a framework that directly models gaze as a joint distribution of temporal gaze positions conditioned upon both top-down and bottom-up information. In particular, GazeFlow uses conditional flow matching (CFM): a learned velocity field iteratively transports a Gaussian noise sample into a plausible gaze trajectory drawn from this joint distribution. The velocity field is conditioned on bottom-up visual features extracted by a video encoder and on top-down task information obtained by globally querying these features. On standard datasets, GazeFlow achieves state-of-the-art performance on per-frame metrics, and the generated trajectories align better with human gaze temporal dynamics. The project page and source code are at: https://horizon-lab.org/gazeflow/
