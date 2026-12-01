---
title: "BiFocal: Self-Evolving Local-Global Memory Agents for Long-Video Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39242"
tags: ["BiFocal", "长视频推理", "多智能体记忆"]
---

# BiFocal: Self-Evolving Local-Global Memory Agents for Long-Video Reasoning

提出局部-全局记忆的多智能体长视频推理系统，十二个基准预算设定下准确率提升1.2至9.1点。

[阅读原文](https://arxiv.org/abs/2611.39242)

## 内容

arXiv:2611.39242v1 Announce Type: cross
Abstract: Long-video reasoning is challenging because a video is long and redundant, while the evidence for a question is sparse and spread over time. Memory agents are a promising multi-agent answer: a team of agents, each reading one part of the video, can keep useful observations and reuse them for later questions. Existing memory designs, however, focus on search or storage and keep one shared store for the whole video. Such a store does not record which agent wrote an entry or whether the entry was checked against the video, so one policy must learn both what to keep and what to share, and unreliable entries are reused. We argue that memory should be organized by role and scope, and that agents should learn to build, check, and evolve it. We propose \textbf{BiFocal}, a multi-agent system with local and global memory. Each Reader agent watches one part of the video and keeps detailed notes as local memory. These notes are ordered by time into a shared global memory. The orchestrator, which decides what to read and answers, checks a global entry against its source video frames before citing it. The Readers and the orchestrator learn separate policies from task outcome with role-specific costs. We train on the MLVU development split and test on LVBench, Video-MME, LongVideoBench, and the MLVU test split. At three matched call and frame budgets, BiFocal is more accurate than a fixed prompt policy with the same memory in all twelve benchmark-budget settings, by 1.2 to 9.1 points, with 14 to 20 percent fewer calls.
