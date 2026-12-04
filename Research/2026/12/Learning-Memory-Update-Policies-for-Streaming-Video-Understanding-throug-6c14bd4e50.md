---
title: "Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04928"
tags: ["MURL", "流式视频理解", "记忆更新"]
---

# Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning

提出MURL，用强化学习训练视觉Token保留策略，在Qwen3.5骨干上验证流式视频理解中记忆更新的有效性。

[阅读原文](https://arxiv.org/abs/2612.04928)

## 内容

arXiv:2612.04928v1 Announce Type: cross
Abstract: Streaming video understanding requires compact memory that preserves useful information as new observations arrive. Existing training-free methods often compress visual memory using heuristic criteria, while conventional KV-cache pruning has limited applicability to the linear-attention layers of hybrid backbones. We propose MURL (Memory Update Reinforcement Learning), a framework that learns visual-token retention policies for recursive memory updates through reinforcement learning. With the vision-language backbone frozen, a lightweight selector scores tokens from retained history and newly arrived observations. A history gate combines current contextual scores with stored importance estimates to guide repeated compression. We train the policy using video-level caption feedback from a frozen backbone. Experiments with Qwen3.5-4B and Qwen3.5-9B on StreamingBench, OVO-Bench and Video-MME under a streaming protocol demonstrate the effectiveness of learned memory updates for streaming video understanding.
