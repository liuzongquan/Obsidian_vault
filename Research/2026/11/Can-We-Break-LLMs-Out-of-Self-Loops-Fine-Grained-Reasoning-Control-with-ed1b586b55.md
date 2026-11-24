---
title: "Can We Break LLMs Out of Self-Loops? Fine-Grained Reasoning Control with Activation Steering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18100"
tags: ["SOPHIA", "激活引导", "自循环"]
---

# Can We Break LLMs Out of Self-Loops? Fine-Grained Reasoning Control with Activation Steering

提出免训练方法SOPHIA，用隐状态对比方向与在线自循环检测器干预推理，提升推理轨迹跳出循环的比例。

[阅读原文](https://arxiv.org/abs/2607.18100)

## 内容

arXiv:2607.18100v2 Announce Type: replace
Abstract: Extended reasoning is now standard for frontier Large Language Models (LLMs), yet the trajectories they produce remain largely uncontrolled, and inference-time methods for shaping them act mostly at the input or token level. We take a transition-level view: treating each reasoning trace as a sequence of latent states, we show that failing traces tend to get stuck in self-loops that re-enter the same state without progress. We then ask a narrow controllability question: can an inference-time activation intervention drive the model out of its current latent state on the next step? and answer it with SOPHIA: Steering Of reasoning Processes via Hidden-state Intervention and Activations. Training-free, SOPHIA extracts per source state a contrastive residual-stream direction that separates steps exiting the state from steps that stay, and applies it through an online self-loop detector. Across three models and four datasets, SOPHIA raises the loop-exit rate over greedy decoding, and the effect is direction-specific: norm-matched random offsets do not reproduce it and sign-flipping suppresses it. We establish latent reasoning states as a causally manipulable interface and self-loop exit as a concrete control primitive.
