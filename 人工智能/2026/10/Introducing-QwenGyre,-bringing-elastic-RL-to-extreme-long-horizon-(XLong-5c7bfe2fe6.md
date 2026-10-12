---
title: "Introducing QwenGyre, bringing elastic RL to extreme-long-horizon (XLong) agent training. ✨\n\nIt laun..."
source: "Qwen(@Alibaba_Qwen)"
category: "人工智能"
score: 88
published: "2026-10-12T21:11:37+08:00"
link: "https://x.com/Alibaba_Qwen/status/2109633085658808515"
tags: ["QwenGyre", "弹性RL", "NL2RepoBench"]
---

# Introducing QwenGyre, bringing elastic RL to extreme-long-horizon (XLong) agent training. ✨

It laun...

阿里Qwen发布QwenGyre弹性RL框架，弹性调度提速1.85倍，NL2RepoBench从52.5%升至58.5%。

[阅读原文](https://x.com/Alibaba_Qwen/status/2109633085658808515)

## 内容

Introducing QwenGyre, bringing elastic RL to extreme-long-horizon (XLong) agent training. ✨  
  
It launches with two core designs: 🥳  
- Elastic Scheduler: reallocates GPUs between rollout & training as demand shifts—live executions never interrupted. Up to 1.85× speedup over Colocate, 1.78× over Async.  
- Trajectory Processor: turns branching executions (compaction, sub-agents, retries) into prefix-shared trajectory trees with bounded, deduplicated training samples. Partial progress after timeout still gets scored.  
  
Scaled to Qwen3.8-2.4T-A95B with ~700K tokens per rollout, QwenGyre lifts NL2RepoBench from 52.5% to 58.5% in 48 steps, cutting end-to-end training time by ~44% vs Async.  
  
🔗 Read the paper[arxiv.org/abs/2609.33848](https://arxiv.org/abs/2609.33848)sk

![Tweet Image](https://pbs.twimg.com/media/HUboWdbboAA70KJ.jpg)

💬18🔄13❤️138👀5780📊36
