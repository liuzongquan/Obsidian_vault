---
title: "MedMemoryBench: Benchmarking Agent Memory in Personalized Healthcare"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.11814"
tags: ["MedMemory", "医疗记忆", "个性化医疗"]
---

# MedMemoryBench: Benchmarking Agent Memory in Personalized Healthcare

提出MedMemoryBench，基于约2000会话和16000轮交互评估医疗智能体记忆与饱和现象。

[阅读原文](https://arxiv.org/abs/2605.11814)

## 内容

arXiv:2605.11814v2 Announce Type: replace
Abstract: The large-scale deployment of personalized healthcare agents demands memory mechanisms that are exceptionally precise, safe, and capable of long-term clinical tracking. However, existing benchmarks primarily focus on daily open-domain conversations, failing to capture the high-stakes complexity of real-world medical applications. Motivated by the stringent production requirements of an industry-leading health management agent serving tens of millions of active users, we introduce MedMemoryBench. We develop a human-agent collaborative pipeline to synthesize highly realistic, long-horizon medical trajectories based on clinically grounded, synthetic patient archetypes. This process yields a massive, expertly validated dataset comprising approximately 2,000 sessions and 16,000 interaction turns. Crucially, MedMemoryBench departs from traditional static evaluations by pioneering an "evaluate-while-constructing" streaming assessment protocol, which precisely mirrors dynamic memory accumulation in production environments. Furthermore, we formalize and systematically investigate the critical phenomenon of memory saturation, where sustained information influx actively degrades retrieval and reasoning robustness. Comprehensive benchmarking reveals severe bottlenecks in mainstream architectures, particularly concerning complex medical reasoning and noise resilience. By exposing these fundamental flaws, MedMemoryBench establishes a vital foundation for developing robust, production-ready medical agents.
