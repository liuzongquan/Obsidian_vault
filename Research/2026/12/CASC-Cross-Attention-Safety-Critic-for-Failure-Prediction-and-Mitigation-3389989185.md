---
title: "CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04466"
tags: ["CASC", "VLA安全", "失败预测"]
---

# CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation

提出交叉注意力安全评论家CASC，从VLM键值缓存预测动作专家失败，重排候选使碰撞失败减少15%。

[阅读原文](https://arxiv.org/abs/2612.04466)

## 内容

arXiv:2612.04466v1 Announce Type: cross
Abstract: A generalist policy must continuously navigate a diverse range of hazards under uncertainty and latency. Yet, state-of-the-art driving foundation models exhibit collision rates that are orders of magnitude higher than those of humans. Moreover, existing methods treat failure as the binary complement of success, obscuring differences in severity and frequency. We investigate whether a VLA forecasts its own safety failures from the latent state of its underlying VLM, enabling proactive failure prediction and mitigation. To investigate this, we introduce the Cross-Attention Safety Critic (CASC), which predicts (a) the distribution of downstream action-expert (AE) failures and (b) the safety values of candidate trajectories. We demonstrate the CASC achieves the strongest failure prediction compared to foundation-model baselines, probing methods, and the VLA's own VLM. Furthermore, using the CASC to rank AE actions for selection reduces failures by 15% with only one additional candidate draw. Together, these results establish the VLM's key-value cache as a resource for predicting and mitigating unsafe behavior.
