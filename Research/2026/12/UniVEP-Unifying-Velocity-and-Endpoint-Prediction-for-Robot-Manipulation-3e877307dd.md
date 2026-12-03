---
title: "UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26103"
tags: ["UniVEP", "速度终点联合预测", "机器人操作"]
---

# UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation

提出UniVEP统一速度与终点预测并按噪声水平切换，RoboTwin单次运行成功率61.36%，推理延迟降低77.1%。

[阅读原文](https://arxiv.org/abs/2611.26103)

## 内容

arXiv:2611.26103v2 Announce Type: replace-cross
Abstract: Flow-matching robot policies usually use one prediction target throughout action generation, even though recovering actions from noise and polishing nearly clean actions bring different challenges. We systematically compare velocity prediction (V), endpoint prediction (X), and velocity-weighted endpoint prediction (X--V) across multiple robot policies, benchmarks, and inference budgets. On StarVLA and LiLa-WAM, X--V works best for few-step generation, while V gains more from iterative refinement. We further uncover their complementary strengths across noise levels: clean actions have concentrated covariance spectra, endpoint predictions stay more stable under high noise, and velocity predictions offer more accurate corrections near clean actions. Inspired by these findings, we introduce UniVEP, which learns both prediction targets together with consistency supervision and switches from endpoint recovery to velocity refinement as noise drops. Each step only needs one network run, and joint training also boosts single-step endpoint generation. Tests on simulated and real-world manipulation show better success rates and efficiency. On RoboTwin, UniVEP hits 61.36% success with one StarVLA run, beating the best single-target baseline at sixteen runs (59.96%). With LiLa-WAM, two runs outperform the best sixteen-step single-target baseline and cut inference latency by 77.1%.
