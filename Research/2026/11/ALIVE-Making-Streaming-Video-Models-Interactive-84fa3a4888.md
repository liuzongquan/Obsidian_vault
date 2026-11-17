---
title: "ALIVE: Making Streaming Video Models Interactive"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21366"
tags: ["ALIVE", "流式视频", "交互式"]
---

# ALIVE: Making Streaming Video Models Interactive

提出可主动监控与征求反馈的交互式流式视频模型，构建两阶段训练数据与FSI-Bench，四项公开基准总体得分最高。

[阅读原文](https://arxiv.org/abs/2611.21366)

## 内容

arXiv:2611.21366v1 Announce Type: new
Abstract: Streaming video LLMs can continuously observe the world, yet often handle user requests in isolation. We introduce ALIVE, an interactive streaming video model supporting proactive monitoring, streaming task coordination, and feedback-seeking interaction. We construct ALIVE-SFT-288K and ALIVE-RL-3K for two-stage training. Contrastive supervised fine-tuning teaches when and how to respond, while reinforcement learning with Behavior-Aligned Credit Assignment (BACA) combines trajectory-level and local advantages to refine decisions, responses, and silence across multi-turn interactions. We also introduce FSI-Bench to evaluate feedback seeking and subsequent task completion. ALIVE achieves the highest overall scores among the compared models on four public benchmarks and FSI-Bench, demonstrating strong streaming understanding and interactive capabilities.
