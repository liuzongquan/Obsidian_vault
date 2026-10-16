---
title: "Brilliant paper on scaling research agents from UC Berkeley.\n\n(bookmark it)\n\nThey propose an unexpec..."
source: "elvis(@omarsar0)"
category: "学术研究"
score: 80
published: "2026-10-16T09:50:02+08:00"
link: "https://x.com/omarsar0/status/2110911109964386460"
tags: ["UC Berkeley", "research agent", "遗忘机制"]
---

# Brilliant paper on scaling research agents from UC Berkeley.

(bookmark it)

They propose an unexpec...

转述 Berkeley 论文：周期性丢弃 agent 会话历史，多任务上较并行 agent 提升至多 15%。

[阅读原文](https://x.com/omarsar0/status/2110911109964386460)

## 内容

Brilliant paper on scaling research agents from UC Berkeley.  
  
(bookmark it)  
  
They propose an unexpected and interesting way to scale automated research with agents.  
  
It's common to see research agents keep their full history and iterate on it to solve a task. After a while, each agent anchors on its own past attempts, makes smaller edits, and extra budget stops improving things.  
  
So this work induces forgetting in the agents.  
  
Periodically, they discard each agent's session and the candidate history, and then restart from the best candidate found so far.  
  
Across heuristic programming, kernel optimization, and model training tasks, this gives up to 15% over parallel agents and up to 39% over a single agent with the same budget.  
  
[arxiv.org/abs/2610.20563](https://arxiv.org/abs/2610.20563)  
  
Chat with Paper: [academy.dair.ai/papers/scaling…](https://academy.dair.ai/papers/scaling-discovery-requires-forgetting-2610.20563)

![Tweet Image](https://pbs.twimg.com/media/HUt2d4qa4AAd8tE.jpg)

💬6🔄1❤️14👀2400📊9
