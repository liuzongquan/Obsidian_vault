---
title: "If you think of the LLM as the CPU, context as scarce RAM, disk as storage, and tools as I/O, one-by..."
source: "Aravind Srinivas(@AravSrinivas)"
category: "综合"
score: 79
published: "2026-12-04T04:10:05+08:00"
link: "https://x.com/AravSrinivas/status/2128582565695193178"
tags: ["Code Mode", "QuickJS", "Agent内核"]
---

# If you think of the LLM as the CPU, context as scarce RAM, disk as storage, and tools as I/O, one-by...

Perplexity CEO类比操作系统，解释Code Mode与嵌入式QuickJS如何让Agent循环更接近系统内核。

[阅读原文](https://x.com/AravSrinivas/status/2128582565695193178)

## 内容

If you think of the LLM as the CPU, context as scarce RAM, disk as storage, and tools as I/O, one-by-one JSON tool calling is basically synchronous blocking I/O where every raw byte gets copied into RAM.  
  
Code Mode + embedded QuickJS + exec\_wait moves the agent loop closer to an actual OS kernel: deterministic loops and filtering run outside the neural net, raw state sits on disk, and slow I/O runs asynchronously.

💬1🔄0❤️0👀1377📊1
