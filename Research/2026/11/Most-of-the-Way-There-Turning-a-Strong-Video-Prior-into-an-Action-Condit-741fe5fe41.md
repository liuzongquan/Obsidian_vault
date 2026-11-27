---
title: "Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34435"
tags: ["Dianjing", "动作条件世界模型", "视频先验"]
---

# Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model

论文提出Dianjing，仅训练33B视频模型0.34%参数实现动作条件世界模型，WorldOracle五项中四项最佳。

[阅读原文](https://arxiv.org/abs/2611.34435)

## 内容

arXiv:2611.34435v1 Announce Type: cross
Abstract: Modern video generators excel at producing visually plausible futures guided by text and image prompts. Yet their emphasis on semantic plausibility does not guarantee fidelity to the physical consequences of specific actions. Action-conditioned world models (ACWMs), in contrast, aim to simulate how the world responds to robot actions, enabling scalable policy evaluation and improvement without costly real-world rollouts. The challenge is not merely to generate a plausible future, but to predict what follows from a specific physical action. As video priors grow stronger, we ask how little adaptation is truly needed to bridge this gap. We introduce Dianjing, a minimal recipe that preserves and unlocks the capabilities of strong video priors through unified physical action conditioning, training concentrated at the high noise levels where motion and layout, and thus the consequences of actions, are decided, and native history conditioning. Built upon MiniMax H3, a 33B video foundation model, Dianjing freezes the pretrained backbone and trains only 0.34% of its parameters using approximately 65 hours of robot video across two embodiments, without additional robot-specific pretraining or camera calibration. Controlled ablations show that where training is allocated across noise levels matters more than how actions enter the network. On WorldOracle, which evaluates predictions against paired real-world executions, Dianjing achieves the best scores on four of the five evaluation tracks and ranks second on AgiBot-Long. Our findings suggest that strong video priors already bring us most of the way to world modeling; lightweight physical action grounding can unlock their potential for real-world prediction.
