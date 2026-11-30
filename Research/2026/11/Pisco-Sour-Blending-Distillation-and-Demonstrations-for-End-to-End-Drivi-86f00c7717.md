---
title: "Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37909"
tags: ["Pisco Sour", "端到端驾驶", "蒸馏"]
---

# Pisco Sour: Blending Distillation and Demonstrations for End-to-End Driving

提出混合特权RL教师在线蒸馏与人类演示的后训练配方Pisco Sour，FlashDrive每违规里程从0.9升至5.6公里。

[阅读原文](https://arxiv.org/abs/2611.37909)

## 内容

arXiv:2611.37909v1 Announce Type: cross
Abstract: End-to-end driving policies that imitate human driving logs are limited by the state coverage of the recordings, which makes these models prone to compounding errors in closed-loop deployment. Addressing this via closed-loop training, such as reinforcement learning (RL), remains challenging. RL for end-to-end driving requires exploration in costly sensor simulations to optimize a reward function that specifies only a subset of the desired qualities of driving behavior. In this work, we propose {Pisco Sour}, a post-training recipe for end-to-end driving models that mixes on-policy distillation of a student policy from a privileged RL teacher (Pisco) with human demonstrations (Sour). The teacher is trained with RL in lightweight simulations of bounding boxes and maps, while our distillation in a sensor simulator uses about $700\times$ fewer environment interactions than training the teacher. Regularizing the distillation with human demonstrations reduces undesired behaviors that the student would otherwise inherit from the teacher's limited observation space and reward function. In AlpaSim, Pisco Sour raises the distance driven per infraction of a 68M-parameter TransFuser from 1.7 to 3.1 km and of the 10B-parameter vision-language-action model FlashDrive from 0.9 to 5.6 km. Pisco gives most of the score gain, and Sour restores human driving norms at equal or higher score.
