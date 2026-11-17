---
title: "Banger paper from Google on RSI.\n\n(bookmark it)\n\nThey propose an approach for continual recursive se..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-11-17T22:39:02+08:00"
link: "https://x.com/omarsar0/status/2122701047118635485"
tags: ["RSI", "自改进记忆", "harness优化"]
---

# Banger paper from Google on RSI.

(bookmark it)

They propose an approach for continual recursive se...

博主解读 Google 新论文：在 harness 层实现持续递归自改进，SIM 在十次编码运行平均提升 2.36 分。

[阅读原文](https://x.com/omarsar0/status/2122701047118635485)

## 内容

Banger paper from Google on RSI.  
  
(bookmark it)  
  
They propose an approach for continual recursive self-improvement at the harness level. They also propose their own self-improving memory system for the harness optimizer.  
  
This clearly highlights the importance of traces and having a functional, adaptive, and structured persistent memory system in your harness.  
  
They show that a harness optimizer improves 9 of 10 continued runs when it remembers why it made each past edit.  
  
They discuss that a common problem shows up when you change the model or the benchmark. An Opus-evolved harness started at 68.41 on Gemini, below the 73.89 of the plain seed harness.  
  
Self-Improvement Memory groups past edits by the harness problem they addressed. For each edit, it stores the rationale, predicted outcome, observed outcome, and evaluation context. The proposer and the selector both read it before making new changes.  
  
Across four domains, including Terminal-Bench 2.1 to Terminal-Bench 4, SIM beats continuing from the harness alone in six cross-dataset and four Opus-to-Gemini settings. Across ten coding runs, it adds 2.36 points on average (p=0.003).  
  
If you evolve harnesses automatically, store the reasons and results of each edit next to the code.  
  
[arxiv.org/abs/2611.18856](https://arxiv.org/abs/2611.18856)  
  
Chat with Paper: [academy.dair.ai/papers/self-im…](https://academy.dair.ai/papers/self-improvement-memory-enables-continual-recursive-self-improvement-2611.18856)

![Tweet Image](https://pbs.twimg.com/media/HXVZWhqa4AAYavx.jpg)

💬3🔄1❤️9👀940📊6
