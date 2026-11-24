---
title: "MVAgent: Per-Video Agents under Global Coordination for Multi-Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29154"
tags: ["MVAgent", "多视频理解", "全局协调"]
---

# MVAgent: Per-Video Agents under Global Coordination for Multi-Video Understanding

论文提出MVAgent，为每个视频配置LocalAgent并由GlobalAgent协调，多视频基准平均提升约5分且速度提升1.8-2.7倍。

[阅读原文](https://arxiv.org/abs/2611.29154)

## 内容

arXiv:2611.29154v1 Announce Type: new
Abstract: Multi-video understanding requires systems to combine evidence from different videos for cross-video reasoning. Answering such questions involves two kinds of decisions. Observation decisions must adapt to each video's content, whereas cross-video judgments require relating evidence from different videos based on the question. Most existing agents make both kinds of decisions in one controller, whose context accumulates observations from every video. We separate them in MVAgent, a training-free Multi-Video Understanding Agent framework with one LocalAgent per video. Each LocalAgent plans observations of its own video and keeps a private observation history. A GlobalAgent coordinates cross-video reasoning by instructing the LocalAgents and combining their reports with joint observation. We evaluate MVAgent on CVBench, MVU-Eval, and CrossVid, using three Qwen3.5 models of different sizes and GPT-6-sol. With Qwen3.5, our framework improves aggregate benchmark scores by 5.1 points on average over Single-pass inference with the same model and by 5.0 points over the strongest prior agent using the same model. With GPT-6-sol, the average gain over Single-pass inference with the same model is 4.3 points. On the same hardware, MVAgent also runs 1.8-2.7 times faster than prior agents of comparable size.
