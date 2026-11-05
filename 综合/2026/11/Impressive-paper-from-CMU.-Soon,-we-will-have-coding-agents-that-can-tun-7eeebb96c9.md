---
title: "Impressive paper from CMU.\n\nSoon, we will have coding agents that can tune the entire stack, from pr..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-11-05T21:48:01+08:00"
link: "https://x.com/omarsar0/status/2118339557154504969"
tags: ["ServerBench", "Claude Sonnet 5.5", "推理服务优化"]
---

# Impressive paper from CMU.

Soon, we will have coding agents that can tune the entire stack, from pr...

CMU 论文 ServerBench 用编码 Agent 自动设计 LLM 服务系统，最佳方案每 GPU 美元价值达 vLLM 基线 4.87 倍。

[阅读原文](https://x.com/omarsar0/status/2118339557154504969)

## 内容

Impressive paper from CMU.  
  
Soon, we will have coding agents that can tune the entire stack, from prompts to token serving.  
  
This work experiments with coding agents to tune an LLM serving stack.  
  
They get Claude Sonnet 5.5 to build a serving system for Gemma E4B that delivers 4.87x the value per GPU dollar of the vLLM reference.  
  
ServerBench asks coding agents to design a complete, specialized serving system and decide how many concurrent sessions to run. The score is latency-qualified token value per dollar of GPU cost, measured by replaying real coding sessions with their dependencies intact. An independent check verifies the system works.  
  
Across 11 coding-agent models and three deployments, 22 of 33 runs produced a verified system and 13 beat the strongest baseline.  
  
The best designs raised capacity and chose the load to match it. Failed runs often shipped optimizations whose new code paths were never tested.  
  
[arxiv.org/abs/2611.06841](https://arxiv.org/abs/2611.06841)  
  
Chat with Paper: [academy.dair.ai/papers/serverb…](https://academy.dair.ai/papers/serverbench-how-can-your-coding-agents-design-specialized-llm-serving-systems-2611.06841)

![Tweet Image](https://pbs.twimg.com/media/HWXama6a0AAVtN0.jpg)

💬34🔄5❤️33👀2721📊34
