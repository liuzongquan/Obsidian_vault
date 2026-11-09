---
title: "MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09721"
tags: ["MemoryDojo", "记忆投毒", "Agent安全"]
---

# MemoryDojo: Benchmarking Poisoning Through LLM Agent Memory

发布MemoryDojo基准，含155条多会话轨迹，量化五种记忆系统下投毒传播与影响差异。

[阅读原文](https://arxiv.org/abs/2611.09721)

## 内容

arXiv:2611.09721v1 Announce Type: cross
Abstract: LLM agents benefit from using memory systems to improve performance on long-horizon, multi-session tasks. However, memory introduces a critical attack surface. Malicious instructions encountered in one session may be stored and propagated through memory before being retrieved and acted upon in later sessions. Because memory systems differ in how they process and retrieve information, the downstream effects of poisoning can vary significantly across systems. To quantify the effects of poisoning across different memory architectures, we introduce MemoryDojo, a benchmark for tracing the lifecycle of poisoned information through agent memory and measuring its influence on subsequent agent behavior. MemoryDojo is easily extensible, consists of 155 multi-session long-horizon trajectories covering four domains, and supports five different memory systems. Through our evaluation, we find that all memory systems are susceptible to memory poisoning, with substantial variation in downstream effects. We further propose a memory-aware poison optimization process that increases the poisoning efficacy, highlighting differences between memory architectures. We hope that MemoryDojo will support research on understanding and mitigating agentic memory risks.
