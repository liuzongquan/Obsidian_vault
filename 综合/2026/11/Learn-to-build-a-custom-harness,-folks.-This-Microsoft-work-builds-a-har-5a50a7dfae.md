---
title: "Learn to build a custom harness, folks.\n\nThis Microsoft work builds a harness to improve long-contex..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-11-10T22:23:02+08:00"
link: "https://x.com/omarsar0/status/2120160305347260443"
tags: ["LongCapHarness", "Llama3-8B", "长上下文"]
---

# Learn to build a custom harness, folks.

This Microsoft work builds a harness to improve long-contex...

博主解读微软论文：用自动构建的 harness 让 Llama3-8B 长上下文基准平均提升 64.18 分。

[阅读原文](https://x.com/omarsar0/status/2120160305347260443)

## 内容

Learn to build a custom harness, folks.  
  
This Microsoft work builds a harness to improve long-context reasoning without synthetic data or post-training.  
  
(bookmark it)  
  
They show that Llama3-8B gains 64.18 points on average across long-context benchmarks with no training at all. The gain comes from the harness.  
  
It breaks long-context tasks into capability primitives. A strong agent then rewrites those primitives, the state they track, and the control logic over many rounds of self-improvement on a development set.  
  
The harness built for Llama3-8B transfers to Qwen2.5-3B. On HELMET and RULER, it beats NExtLong and PolicyLong, which rely on data synthesis and training, at less than half their estimated cost.  
  
The harness is written by GPT-5.6-Sol, and results drop sharply when the small models build their own.  
  
The takeaway: before post-training a small model for long context, try improving the harness around it.  
  
[arxiv.org/abs/2611.10463](https://arxiv.org/abs/2611.10463)  
  
Chat with Paper: [academy.dair.ai/papers/longcap…](https://academy.dair.ai/papers/longcapharness-capability-guided-auto-harnessing-for-long-context-reasoning-2611.10463)

![Tweet Image](https://pbs.twimg.com/media/HWxSj6faYAAPrr1.jpg)

💬18🔄2❤️25👀2001📊21
