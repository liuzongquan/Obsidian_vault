---
title: "Was the Model Given the Right Action? Auditing and Repairing Action Interfaces in Navigation World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34739"
tags: ["NWM", "动作接口", "DreamSim"]
---

# Was the Model Given the Right Action? Auditing and Repairing Action Interfaces in Navigation World Models

审计导航世界模型训练与推理动作编码差异，修正后视觉预测误差降低42%。

[阅读原文](https://arxiv.org/abs/2611.34739)

## 内容

arXiv:2611.34739v1 Announce Type: new
Abstract: World models are evaluated by predicting future observations from actions. These evaluations assume that actions are prepared the same way as during training, but an unchecked mismatch can make a model appear less accurate than it is. We audit this assumption in Navigation World Models (NWM) and find three interacting differences between its training and rollout code. Correcting the inputs, without retraining, reduces mean visual prediction error by 42%, measured with DreamSim on the RECON navigation dataset. The correction also changes the ranking of NWM checkpoints in an exploratory analysis and removes or reduces two alternative models' measured advantages. Correcting only the normalization offset instead increases error, showing why interacting mismatches must be checked together. To test whether sensitivity to input preparation extends beyond NWM, we deliberately introduce encoding errors into two alternative models; both become less accurate. We introduce ActRosetta, a tool that checks whether action encoding matches training, identifies supported causes of disagreement, and repairs inputs when sufficient information is available. Repair helps little where predictions barely respond to actions, the tool's diagnosis has limited coverage, and improved control remains unproven. For any action-conditioned world model, the lesson is the same: before reporting rollout error, verify that evaluation encodes actions exactly as training did.
