---
title: "Highly recommended paper from NVIDIA.\n\n(bookmark it)\n\nThere is a lot of debate about whether to use ..."
source: "elvis(@omarsar0)"
category: "综合"
score: 84
published: "2026-11-04T20:25:01+08:00"
link: "https://x.com/omarsar0/status/2117956281910829083"
tags: ["NVIDIA论文", "上下文压缩", "SWE-bench"]
---

# Highly recommended paper from NVIDIA.

(bookmark it)

There is a lot of debate about whether to use ...

NVIDIA论文显示频繁压缩上下文几乎不损精度，Opus 4.5在SWE-bench得70.2、峰值上下文由32K降至8K

[阅读原文](https://x.com/omarsar0/status/2117956281910829083)

## 内容

Highly recommended paper from NVIDIA.  
  
(bookmark it)  
  
There is a lot of debate about whether to use context compaction aggressively.  
  
They show that with frequent compaction, frontier language models lose little to no accuracy on a broad range of long-horizon and long-input tasks while keeping their context short.  
  
With one action per context, Claude Opus 4.5 scores 70.2 on SWE-bench Verified against 70.0 with the full history. Median peak context drops from 32K to 8K tokens.  
  
The agent carries a short summary of its state between steps instead of the whole transcript. Simple compaction at the end of a conversation often does better than the full history, and Opus goes from 70.0 to 74.8 with it.  
  
This also matters for cost. Later tokens cost more to generate than earlier ones, up to 7x on frontier open-weight models.  
  
The pattern holds on Terminal-Bench, FRAMES, BFCLv3 and multilingual SWE-bench, with modest losses in some settings.  
  
Before paying for million-token agent runs, it's worth testing aggressive compaction on your own tasks.  
  
[arxiv.org/abs/2611.05306](https://arxiv.org/abs/2611.05306)  
  
Chat with Paper: [academy.dair.ai/papers/you-don…](https://academy.dair.ai/papers/you-dont-need-long-context-2611.05306)

![Tweet Image](https://pbs.twimg.com/media/HWR-A3haMAA_4rw.jpg)

💬144🔄113❤️877👀46013📊393
