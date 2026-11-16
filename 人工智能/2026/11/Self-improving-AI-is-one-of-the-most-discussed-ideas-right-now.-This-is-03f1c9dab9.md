---
title: "Self-improving AI is one of the most discussed ideas right now.\n\nThis is one of the most exciting pa..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 82
published: "2026-11-17T04:40:02+08:00"
link: "https://x.com/omarsar0/status/2122429507756069008"
tags: ["AutoRL", "Qwen3", "强化学习"]
---

# Self-improving AI is one of the most discussed ideas right now.

This is one of the most exciting pa...

AutoRL用多智能体监督在线RL训练，将Qwen3在AIME 2024成绩从46.67%提升至66.67%。

[阅读原文](https://x.com/omarsar0/status/2122429507756069008)

## 内容

Self-improving AI is one of the most discussed ideas right now.  
  
This is one of the most exciting papers I've read recently on the topic.  
  
(bookmark it)  
  
It proposes AutoRL, which lifts Qwen3 on AIME 2024 from 46.67% to 66.67% by letting agents supervise a live RL run instead of following a fixed recipe.  
  
AutoRL works like an RL researcher on call.  
  
Perceptor agents watch training curves, rollouts, and evaluations and flag problems. Three Proposer agents diagnose the issue and suggest changes. An Orchestrator approves them and applies them with a hot update or a restart from a checkpoint.  
  
On math, AIME 2025 and HMMT 2025 each improve by 11.67 points. On agentic coding with LongCat-Flash-Lite, pass[@1](https://x.com/1) rises from 52.29% to 65.13% over a long unattended run with interruptions.  
  
Given a deliberately broken recipe, AutoRL found and fixed the problems.  
  
The authors say agents can already handle routine RL supervision. Validating each change still takes a lot of compute.  
  
[arxiv.org/abs/2611.17790](https://arxiv.org/abs/2611.17790)  
  
Chat with Paper: [academy.dair.ai/papers/autorl-…](https://academy.dair.ai/papers/autorl-a-multi-agent-system-towards-autonomous-reinforcement-learning-2611.17790)

![Tweet Image](https://pbs.twimg.com/media/HXRiY4CaMAAuPRy.jpg)

💬9🔄4❤️24👀2179📊15
