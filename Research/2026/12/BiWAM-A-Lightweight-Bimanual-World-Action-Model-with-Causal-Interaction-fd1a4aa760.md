---
title: "BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01138"
tags: ["BiWAM", "双臂操作", "世界动作模型"]
---

# BiWAM: A Lightweight Bimanual World-Action Model with Causal Interaction Modeling

提出轻量双臂世界动作模型BiWAM，用因果交互建模预测各臂中间状态，在RoboTwin 2.0以约13%参数量超过π0.5。

[阅读原文](https://arxiv.org/abs/2612.01138)

## 内容

arXiv:2612.01138v1 Announce Type: new
Abstract: Bimanual manipulation requires each arm to adapt to scene changes caused by the actions of both arms. World-action models anticipate scene evolution, but scene-level supervision leaves each arm's interaction implicit, while terminal forecasting lacks direct supervision of the intermediate states relevant to later movements. We therefore introduce BiWAM, a lightweight bimanual world-action model that learns arm-specific visual states and models their evolution under joint actions through causal interaction modeling. The model integrates three designs: (i) bimanual state learning, which aligns current and future states with a consistent description of each arm's interaction while preserving shared scene information; (ii) action-conditioned consequence prediction, which forecasts each arm's intermediate future state from the preceding candidate actions of both arms; and (iii) causal consequence-action interaction, which organizes joint actions and predicted consequences along a shared timeline, exposing each consequence only to subsequent action positions. Predictive states and coordinated actions are learned jointly. On RoboTwin 2.0, BiWAM (0.44B) achieves 71.18% and 49.30% success under clean and randomized conditions with clean-only training, surpassing $\pi\_{0.5}$ at about 13% of its parameter count. BiWAM-L (0.84B) further improves success to 75.36% and 62.74% under the two conditions, respectively.
