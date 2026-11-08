---
title: "Impressive way to reuse agent trajectories to evolve agent harnesses.\n\nGiven how good LLM agents are..."
source: "elvis(@omarsar0)"
category: "综合"
score: 83
published: "2026-11-09T00:55:02+08:00"
link: "https://x.com/omarsar0/status/2119473781689421855"
tags: ["Evolver", "Agent轨迹", "SWE-bench"]
---

# Impressive way to reuse agent trajectories to evolve agent harnesses.

Given how good LLM agents are...

arXiv论文Evolver把Agent探索轨迹转为可复用Gene经验，320组任务成功率83.13%升至87.50%，token降24.24%。

[阅读原文](https://x.com/omarsar0/status/2119473781689421855)

## 内容

Impressive way to reuse agent trajectories to evolve agent harnesses.  
  
Given how good LLM agents are getting at context awareness, this is worth a look.  
  
This idea isn't new, but it's becoming an important pattern in harness engineering: enabling the agent harness to reuse accumulated knowledge without modifying model parameters.  
  
They introduce Evolver, a framework for transforming transient agent exploration into  
persistent, reusable procedural experience.  
  
They find that Claude Code and Codex solve more tasks and use fewer tokens when they can reuse what earlier runs learned, with no change to the models.  
  
The framework stores that procedural knowledge as structured "Gene" assets. Evolver collects them during exploration, retrieves the relevant ones at the start of a task, and revises them based on feedback.  
  
On a selected diagnostic set of 320 paired runs across Terminal-Bench 2.1, SWE-bench Multilingual, SWE-rebench, and GAIA, task success rises from 83.13% to 87.50%. Recorded token use drops by 24.24%.  
  
On the 265 tasks solved both with and without Evolver, tokens still drop by 17.57%. The agent spends fewer tokens to reach the same result.  
  
[arxiv.org/abs/2611.07595](https://arxiv.org/abs/2611.07595)  
  
Chat with Paper: [academy.dair.ai/papers/evolver…](https://academy.dair.ai/papers/evolver-turning-agent-exploration-into-evolving-capabilities-2611.07595)

![Tweet Image](https://pbs.twimg.com/media/HWniK-Aa0AA2bgc.jpg)

💬61🔄8❤️88👀6495📊71
