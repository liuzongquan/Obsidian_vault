---
title: "Symbolic Guidance for LLM Agents in Distributed Multiagent Coordination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.31963"
tags: ["符号引导", "多智能体协调", "AgentsNet"]
---

# Symbolic Guidance for LLM Agents in Distributed Multiagent Coordination

提出符号引导分类法，在AgentsNet上发现中等自主度（部分伪代码引导）优于完全自主与完全规定。

[阅读原文](https://arxiv.org/abs/2609.31963)

## 内容

arXiv:2609.31963v2 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly deployed as autonomous agents in multi-agent systems, yet their ability to reliably execute distributed coordination protocols remains poorly understood. While AgentsNet, a benchmark framework for distributed coordination among LLM agents, enables such coordination, granting full reasoning autonomy often leads to inconsistent or degraded performance in complex domains.
We hypothesize that coordination can be improved by regulating agent autonomy through symbolic guidance derived from established algorithms. To investigate this, we introduce the \emph{Symbolic Guidance Taxonomy (SGT)}, which characterizes a spectrum of autonomy ranging from open-ended natural language reasoning to fully prescribed algorithmic execution, with intermediate levels providing partial pseudocode guidance. Our results show that intermediate autonomy levels consistently outperform both unguided agents and fully prescriptive specifications. These findings identify autonomy regulation as a key design principle for LLM-based distributed coordination.
