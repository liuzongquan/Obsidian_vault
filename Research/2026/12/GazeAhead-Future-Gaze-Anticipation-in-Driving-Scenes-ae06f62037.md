---
title: "GazeAhead: Future Gaze Anticipation in Driving Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04146"
tags: ["GazeAhead", "注视预测", "自动驾驶"]
---

# GazeAhead: Future Gaze Anticipation in Driving Scenes

论文提出多时间尺度模型 GazeAhead，从自车视频预测未来驾驶员注视分布，KL 散度较最强基线降 9-16%。

[阅读原文](https://arxiv.org/abs/2612.04146)

## 内容

arXiv:2612.04146v2 Announce Type: replace
Abstract: Driver gaze models can provide cues about which parts of a driving scene are relevant to the ongoing task by estimating where drivers direct their visual attention. Recent work has made substantial progress in estimating gaze within observed scenes, while anticipating future driver attention from observed video remains comparatively underexplored. Such anticipation could provide driver-assistance systems with an earlier indication of scene regions that may become relevant before the driver attends to them. To address this gap, we propose GazeAhead, a multi-horizon model that predicts future spatial gaze distributions from egocentric video observed only up to the present, without access to future frames, gaze history, or auxiliary driving signals. GazeAhead adapts driving-pretrained predictive video representations and combines temporal self-attention with recurrent latent forecasting to model gaze across successive future horizons within a single network. Evaluation on BDD-A, TrafficGaze, and DR(eye)VE shows a 9-16% reduction in KL divergence relative to the strongest baseline, alongside best or tied-best correlation and similarity across anticipation horizons (0.5s to 1.8s). Stratifying test samples by Jensen--Shannon divergence between current and future gaze distributions shows that these improvements persist across gaze-change levels, with larger relative gains in correlation and similarity when gaze changes substantially.
