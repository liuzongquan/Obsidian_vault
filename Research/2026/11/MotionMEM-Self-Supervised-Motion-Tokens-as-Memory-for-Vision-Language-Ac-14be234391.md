---
title: "MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36715"
tags: ["MotionMEM", "运动Token", "VLA记忆"]
---

# MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies

提出以自监督运动Token补充帧记忆的MotionMEM，在运动中心任务上以约六分之一token达54%成功率。

[阅读原文](https://arxiv.org/abs/2611.36715)

## 内容

arXiv:2611.36715v1 Announce Type: cross
Abstract: Robot manipulation often requires memory of earlier events, such as how many objects have been placed into a bin. A common memory for vision-language-action policies is a sparse set of sampled past frames. However, frames miss what happens between the sampled instants, and denser sampling raises the computational cost with every added frame. We introduce MotionMEM, which augments the frame memory with self-supervised motion tokens that record the changes between the sampled frames. A motion encoder, built on a frozen video VAE, summarizes each completed window of video into a single token. It is trained to reconstruct the rest of a window from its first frame, so the token captures what changed rather than appearance. On four motion-centric tasks derived from RoboMME, with the memory injected by modulation, adding frames to $\pi\_{0.5}$ stops helping at 45% success, even with eight times the memory. In contrast, MotionMEM reaches 54% with about one sixth of those tokens. Frozen video features and an encoder trained by the action loss alone do not close this gap. The gain carries over to context injection on the same tasks, and to the 16 general memory tasks of RoboMME. Project website: https://hongzefu.github.io/motionmem
