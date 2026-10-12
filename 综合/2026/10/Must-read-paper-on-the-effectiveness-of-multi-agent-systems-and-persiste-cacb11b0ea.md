---
title: "Must-read paper on the effectiveness of multi-agent systems and persistent memory.\n\nWe have recently..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-10-12T21:54:01+08:00"
link: "https://x.com/omarsar0/status/2109643758228869175"
tags: ["多智能体", "持久记忆", "KV缓存14.3MiB"]
---

# Must-read paper on the effectiveness of multi-agent systems and persistent memory.

We have recently...

一篇论文测试三层智能体链与持久记忆，称拆分长上下文可将单次查询峰值 KV 缓存降至 14.3 MiB。

[阅读原文](https://x.com/omarsar0/status/2109643758228869175)

## 内容

Must-read paper on the effectiveness of multi-agent systems and persistent memory.  
  
We have recently seen many viral examples of multi-agent systems scaled via persistent memory.  
  
This work takes a closer look.  
  
They test one three-tier chain-of-agents system.  
  
Splitting long-context work across agents cuts peak KV cache to 14.3 MiB per query, against about 35 MiB for single-pass and RAG baselines.  
  
The persistent trace-recall tier adds 0.368 MiB of peak cache and changes accuracy by +0.015, with a confidence interval that crosses zero.  
  
The authors explain why.  
  
Single-question benchmarks give each item its own evidence and score it independently, so stored traces have nothing useful to recall.  
  
Paper: [arxiv.org/abs/2610.07782](https://arxiv.org/abs/2610.07782)  
  
Chat with Paper: [academy.dair.ai/papers/persist…](https://academy.dair.ai/papers/persistent-memory-in-multi-agent-llm-inference-what-it-costs-what-it-buys-and-wh-2610.07782)

![Tweet Image](https://pbs.twimg.com/media/HUb10UXbQAAXY-s.png)

💬18🔄9❤️28👀2856📊23
