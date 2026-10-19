---
title: "推荐阅读！\n\nTreeOPSD:\n\nTree-Aware Posterior Distillation for Long-Horizon Agentic Reinforcement Learning"
source: "马东锡 NLP(@dongxi_nlp)"
category: "综合"
score: 82
published: "2026-10-19T15:44:20+08:00"
link: "https://x.com/dongxi_nlp/status/2112087438315405565"
tags: ["TreeOPSD", "长程Agent", "RL蒸馏"]
---

# 推荐阅读！

TreeOPSD:

Tree-Aware Posterior Distillation for Long-Horizon Agentic Reinforcement Learning

推荐预印本 TreeOPSD：无需 critic 的长程 Agent 强化学习，通过树状回报回传与逐步目标蒸馏，在 Deep Research 上将 Qwen3-30B-A3B 平均准确率从16.23提升至21.20。

[阅读原文](https://x.com/dongxi_nlp/status/2112087438315405565)

## 内容

推荐阅读！  
  
TreeOPSD:  
  
Tree-Aware Posterior Distillation for Long-Horizon Agentic Reinforcement Learning

![Dr. Cheems Wang 🏡](https://pbs.twimg.com/profile_images/2059122921864622080/kQBSnig-_normal.jpg)

Dr. Cheems Wang 🏡@AlbertW24045555

(1/5) New preprint: TreeOPSD, critic-free RL for long-horizon LLM agents 🌳  
  
Long-horizon agents receive a single outcome reward after many turns, and each rollout batch feeds several sequential mini-batch updates while the policy drifts from the one that sampled it.  
  
TreeOPSD backs terminal rewards up a rollout tree and splits each update into two steps: construct a target for every turn, then match the current policy to it with forward KL.  
  
This leads to:  
• closed-form, bounded turn targets that commute with tree backup, so shared prefixes are trained once with no loss of credit  
• the exact tree policy gradient on the first mini-batch, and updates that stop at the target and reverse after overshoot  
• consistent gains over GRPO, GSPO and a matched tree baseline, largest on the longest-horizon tasks  
  
On Deep Research, TreeOPSD lifts Qwen3-30B-A3B-Thinking-2507 from 16.23 (GRPO) to 21.20 average accuracy.  
  
Title: Tree-Aware Posterior Distillation for Long-Horizon Agentic Reinforcement Learning  
Paper:[arxiv.org/pdf/2610.23181](https://arxiv.org/pdf/2610.23181)B  
Together with [@TencentHunyuan](https://x.com/TencentHunyuan)#LLMM#RLVRR#AIAgentss

![Tweet Image](https://pbs.twimg.com/media/HU9gbDHaIAANqDd.jpg)

[🔗 View Quoted Tweet](https://x.com/AlbertW24045555/status/2112012777154023855)

💬0🔄0❤️1👀356
