---
title: "OVOK: A Recursive Self-Improving Agentic Framework for Video-Based Articulated Robot State Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32185"
tags: ["OVOK", "递归自改进", "关节机器人状态估计"]
---

# OVOK: A Recursive Self-Improving Agentic Framework for Video-Based Articulated Robot State Estimation

论文提出递归自改进智能体框架OVOK，从单视频估计铰接机器人状态，在DREAM-V与RoboKeyGen-V上取得最优结果。

[阅读原文](https://arxiv.org/abs/2611.32185)

## 内容

arXiv:2611.32185v2 Announce Type: replace-cross
Abstract: Recovering articulated robot state from video supports metric spatial sensing for manipulation, scene reconstruction, and action planning. Yet the problem is ill-posed: different intrinsics, camera-to-robot poses, and joint angles can explain similar observations. Prior task-specific regressors typically assume known intrinsics, fit one robot through laborious data collection and robot-specific training, and still transfer poorly across scenes. Foundation models apply to any robot zero-shot, but their estimates have large errors. We present OVOK (One Video to Kinetics), a recursive self-improving agentic framework for this task. Under a human-authored protocol, an agentic initializer constructs robot-specific OVOK-4k; a proposer--executor--verifier loop then jointly evolves tools and executable workflows from feedback. Updated tools and workflows are accepted only when the verifier judges a positive improvement. The retained workflow is frozen for accurate inference. Experiments demonstrate that the evolved workflow achieves state-of-the-art results on DREAM-V and RoboKeyGen-V, delivering robust and accurate estimates.
