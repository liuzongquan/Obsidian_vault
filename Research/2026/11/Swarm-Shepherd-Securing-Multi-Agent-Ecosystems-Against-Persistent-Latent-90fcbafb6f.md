---
title: "Swarm Shepherd: Securing Multi-Agent Ecosystems Against Persistent Latent Compromise"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18693"
tags: ["延迟激活攻击", "多智能体安全", "LangGraph"]
---

# Swarm Shepherd: Securing Multi-Agent Ecosystems Against Persistent Latent Compromise

定义Agentic Sleeper潜伏攻击并提出Swarm Shepherd防御，在LangGraph/CrewAI/AutoGen上可提前约三次会话预警。

[阅读原文](https://arxiv.org/abs/2611.18693)

## 内容

arXiv:2611.18693v1 Announce Type: cross
Abstract: Agentic ecosystems are emerging as a new platform layer in which agents maintain persistent memory, retrieve from shared knowledge bases, execute through tool interfaces, and coordinate through shared states. These capabilities create a security problem that per-turn defenses miss: compromise can accumulate across sessions, agents, and system layers before visible failure. We define this threat as Agentic Sleeper, a system-level adversary that first behaves legitimately, gains routing trust, and later activates across memory, agent logic, and infrastructure. We formulate defense as inference under partial observability and propose Swarm Shepherd, a system-level defense framework centered on an inference filter for early warning, paired with a backward trace-back module for entry attribution. Our analysis yields a two-scale deployment rule that balances longer event histories against broader agent coverage. Across LangGraph, CrewAI, and AutoGen, Agentic Sleeper drift begins 2.7--8.9$\times$ faster than natural baselines, propagates across agents on most topologies, and evades per-turn and stateful defenses above 80\%. Swarm Shepherd warns at least three sessions before visible degradation (2.6 sessions when failure is scored by the benchmark's own task grader), while trace-back reaches 0.69 top-1 accuracy and 0.72 macro-F1 over 24 variants. The two-scale deployment rule is empirically confirmed, and in live end-to-end runs on LangGraph and AutoGen the posterior-guided defense stack drives cross-agent propagation below the self-sustaining regime, which removing only the visibly compromised agent does not achieve.
