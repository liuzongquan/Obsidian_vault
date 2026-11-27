---
title: "Best-of-$N$ Test-Time Steering Can Lead to Reward Hacking in Vision-Language-Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33398"
tags: ["Best-of-N", "奖励破解", "VLA"]
---

# Best-of-$N$ Test-Time Steering Can Lead to Reward Hacking in Vision-Language-Action Models

发现VLA模型best-of-N测试时引导在验证器不准确时会奖励破解，N增大反而偏离真实奖励。

[阅读原文](https://arxiv.org/abs/2611.33398)

## 内容

arXiv:2611.33398v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models have shown promise for general-purpose robotic manipulation, but adapting to changing environmental conditions still remains challenging. Recent test-time steering methods have shown promise in enabling adaptive VLA policies by utilizing additional computation during deployment. In this paper, we consider best-of-$N$ test-time steering for VLA models, where multiple action candidates are sampled from a fixed policy and a verifier is used to select the best one during deployment. We show that increasing $N$ does not always improve performance when the verifier is inaccurate, and can favor candidates whose scores exploit prediction errors, a form of reward hacking. We study this effect on 60 LIBERO-Safety task-level cases using a $\pi\_{0.5}$ policy, with ten repetitions per case. We introduce controlled errors in a MuJoCo trajectory verifier and show that as $N$ increases, selected candidate rewards diverge from the accurate verifier rewards, leading to reward hacking. We also show that verifier calibration and softmax-based candidate selection can mitigate reward hacking in some settings.
