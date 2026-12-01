---
title: "InterMo: Streaming Interactive Co-Speech Motion Generation via Speech-Motion Interleaving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38824"
tags: ["InterMo", "共语动作生成", "流式"]
---

# InterMo: Streaming Interactive Co-Speech Motion Generation via Speech-Motion Interleaving

提出语音-动作交错的流式共语动作生成框架，1,614小时基准综合得分89.4对最强基线75.7，可实时驱动人形机器人。

[阅读原文](https://arxiv.org/abs/2611.38824)

## 内容

arXiv:2611.38824v1 Announce Type: new
Abstract: Interactive co-speech motion generation requires responding to both participants' speech and the preceding exchange while maintaining coherent motion as speech arrives. However, conditioning on separately encoded speech limits joint speech-motion context modeling, while training only on reference motion histories leaves generators unprepared for their own prediction errors. We present InterMo, a streaming framework that generates a target participant's upper-body motion from both participants' speech, supporting monologues and conversations. Speech-motion interleaving places both speech streams and the motion history in a time-aligned causal sequence, where shared self-attention jointly updates their representations at each streaming step and turn-taking cues preserve recent speaking history. Streaming-aligned training directly supervises decoded motion dynamics under mixed reference and predicted histories, with movement regularization against excessive motion and pose drift. On a 1,614 h benchmark curated from five public datasets, InterMo achieves an overall score of 89.4 out of 100 across monologues and conversations, compared with 75.7 for the strongest of six retrained baselines, and most closely follows the ground truth in when to move and remain still during conversation. InterMo also remains stable over long sequences, generating each 80 ms step in 14.6 ms on a single GPU, and runs in real time on two humanoid robots without robot-specific training.
