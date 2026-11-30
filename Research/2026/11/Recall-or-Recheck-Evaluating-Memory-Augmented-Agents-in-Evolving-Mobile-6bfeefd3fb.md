---
title: "Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37136"
tags: ["移动端记忆", "R2-MobileMemory", "Qwen3.8-Max"]
---

# Recall or Recheck? Evaluating Memory-Augmented Agents in Evolving Mobile Environments

提出R2-MobileMemory基准，区分持久记忆与当前应用状态，测试智能体该回忆还是重查，记忆加设备搜索使Qwen3.8-Max成功率从29.2%升至56.3%。

[阅读原文](https://arxiv.org/abs/2611.37136)

## 内容

arXiv:2611.37136v1 Announce Type: new
Abstract: Long-term memory enables agents to retain past experience, yet existing evaluations largely treat accumulated memory as a self-contained source of truth. In an evolving mobile environment, however, historical records may disappear from the current application state while recent updates remain absent from memory. We introduce $R^2$-MobileMemory, an executable benchmark of 513 tasks across ten year-long bilingual mobile worlds that separates persistent memory formed earlier from the current application state, testing when agents should recall, recheck, or combine both sources. Across three agents and eight memory backends, persistent memory and device search are complementary, raising Qwen3.8-Max task success from 29.2\% without memory and 18.1\% without device search to 56.3\% when combined. Strong agents query memory on almost every task that needs earlier records, and most backends store over 90\% of those records, yet agents recover only about half of them even on the strongest backends. Task difficulty grows with the number of records a task requires rather than their age, and for strong agents most of this difficulty disappears once those records are provided. Simple dense retrieval performs on par with more costly LLM-based backends. Forming memory up to evaluation time helps tasks about the current state but hurts tasks that need earlier records, leaving overall success nearly unchanged. Together, these results show that memory-augmented agents depend not only on what memory retains, but also on deciding when to recall and on retrieving complete information from memory and an evolving environment.
