---
title: "Highly recommended read.\n\nSelf-improving memory is starting to look like an important component for ..."
source: "elvis(@omarsar0)"
category: "综合"
score: 80
published: "2026-11-18T06:19:54+08:00"
link: "https://x.com/omarsar0/status/2122817030277509231"
tags: ["自改进记忆", "持续学习", "Meta论文"]
---

# Highly recommended read.

Self-improving memory is starting to look like an important component for ...

研究者综述Meta与Google关于自改进记忆的论文，对比搜索+LoRA微调与RIME强化学习两条路线。

[阅读原文](https://x.com/omarsar0/status/2122817030277509231)

## 内容

Highly recommended read.  
  
Self-improving memory is starting to look like an important component for continual-learning agents.   
  
So pay close attention to this research direction if you are studying recursive self-improvement.  
  
Just last week, I featured a few papers on the topic, and this week both Meta and Google published on it.   
  
(find more references towards the end)  
  
Meta lets a model design its own memory habits.  
  
Then they train those habits into the model weights.  
  
The goal is to allow the system to learn the memory design (what to memorize, how to memorize, and what to recall).  
  
This work is actually in the same vein as RIME, which I wrote some notes on last week: [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2121335666457944226)  
  
Meta first searches for better memory instructions (prompts the model to rewrite itself), then fine-tunes the model (SFT with LoRA) on runs that used the best ones.   
  
RIME, on the other hand, skips the search and uses RL to train one model to solve tasks and write memories, rewarding notes that help on later tasks. It also trains the model to explore so it collects useful information.  
  
Different ways to address the problem.   
  
More useful links below:  
  
Google Self-Improving Memory for Continual Learning - [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2122701047118635485)  
  
How to Train Memory Writing for Continual Learning - [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2121335666457944226)  
  
Can LLM Agents Organize Their Own Memory - [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2120888604402815485)  
  
Continual-ARC - [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2120638750740844672)  
  
Adaptive Memory Selection for LLM Agents - [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2118715786152001580)  
  
MemCredit - [x.com/omarsar0/statu…](https://x.com/omarsar0/status/2121610612040220832)

💬5🔄2❤️9👀1075📊8
