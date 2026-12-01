---
title: "Nothing to Disagree About: Ensemble Disagreement as an Uncertainty Estimate in Frozen-Feature World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38748"
tags: ["世界模型", "集成分歧", "不确定性"]
---

# Nothing to Disagree About: Ensemble Disagreement as an Uncertainty Estimate in Frozen-Feature World Models

测试冻结特征世界模型中集成分歧作为不确定性信号，发现其能排序一步误差，但在长rollout和新颖环境中失效。

[阅读原文](https://arxiv.org/abs/2611.38748)

## 内容

arXiv:2611.38748v1 Announce Type: cross
Abstract: A robot acting through a learned world model must decide when to stop trusting it, and that decision matters most in the case it was never shown. World models built on frozen self-supervised encoders, a common substrate for robot planning, predict point estimates, so the only uncertainty signal their architecture leaves available is the disagreement of an ensemble of latent dynamics predictors. They never decode back to pixels, so the estimate and the error it should anticipate both live in a learned space, and whether one tracks the other in the physical world has not, to our knowledge, been tested.
We test it on DINO-WM and Push-T, probing latents to simulator state so that disagreement is scored in physical units. It proves a fair estimate of difficulty and a poor detector of novelty. One step ahead in distribution it ranks physical error well (rho = 0.56), but over an imagined rollout, the mode a planner runs in, the ranking decays towards chance. When the world itself changes it moves the wrong way: a slippery floor more than doubles physical error while disagreement falls by a quarter, and a lighting change that leaves the physics untouched raises it more than any change in friction does. It follows how much the block is moving; a change in the dynamics leaves it unmoved. Intervening on its input shows why: the predictor is handed the pusher's own velocity and does not read how the block responded, where a change in dynamics shows up.
The signal is quietest exactly when the world has shifted under the robot, so a planner that replans on real observations proceeds confidently into the conditions the gate exists for. Members that do not represent a change in dynamics have nothing to disagree about however they are initialised, so a remedy would have to be architectural, in predictors that read how objects respond to what they did.
