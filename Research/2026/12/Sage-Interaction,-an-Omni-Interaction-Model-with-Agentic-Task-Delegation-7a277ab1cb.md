---
title: "Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02084"
tags: ["Sage-Interaction", "全双工交互", "任务委派"]
---

# Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation

提出Sage-Interaction全双工交互模型，异步委派长任务；FD-Bench V1.5综合分80.73、轮次延迟1.29秒，委派F1领先。

[阅读原文](https://arxiv.org/abs/2612.02084)

## 内容

arXiv:2612.02084v1 Announce Type: new
Abstract: Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with agentic task delegation through asynchronous background execution. To train Sage-Interaction, we develop a role-playing multi-agent system that generates interaction data from real-world scenarios, such as travel planning and scientific calculation. We further introduce an asymmetric objective for audio-video supervision to account for denser audio signals and sparser video signals. At inference time, a real-time frontend delegates longer-running tasks to a backend while continuing to interact with the user; the frontend then incorporates returned results into the ongoing conversation. Across full-duplex audio evaluations, Sage-Interaction achieves state-of-the-art performance on FD-Bench V1.5 with an aggregate score of 80.73 and a turn-taking latency of 1.29 seconds. It also achieves strong performance on streaming video understanding, leading open-source video models. On agentic tasks, it achieves state-of-the-art delegation F1 on Daily Delegation, with a time-to-speech latency of 1.02 seconds.
