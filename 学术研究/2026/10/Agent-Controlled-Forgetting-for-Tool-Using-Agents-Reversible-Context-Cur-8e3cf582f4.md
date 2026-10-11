---
title: "Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 81
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10590"
tags: ["智能体遗忘", "可逆上下文", "Token降50%"]
---

# Agent-Controlled Forgetting for Tool-Using Agents: Reversible Context Curation in Practice

研究智能体可控遗忘：将过期工具结果替换为短笔记并归档原文，输入Token减少50%，成本大幅下降。

[阅读原文](https://arxiv.org/abs/2610.10590)

## 内容

arXiv:2610.10590v1 Announce Type: new
Abstract: Tool-using agents repeatedly carry observations whose useful content can be much smaller than their original payload. We study agent-controlled forgetting: the acting model selects previously observed tool results, replaces each with a short note at its original position, and retains the exact original in a recoverable archive. A Python harness exposes batch archival and explicit recovery without task-specific model training, while protecting user instructions and assistant messages from these operations. In an exploratory OpenTelemetry debugging case followed by an unrelated implementation task, the method ended with 231,951 provider-reported prompt tokens versus 912,492 under retained history, used 50% fewer cumulative input tokens, and had an estimated API cost of USD 1.28-1.44 versus approximately USD 4.38. Both arms passed the two-case primary behavioral oracle; neither fully satisfied the follow-up evaluation. The method made more requests and took 17% longer. A contrasting application-development pair produced no context or cost saving, and an earlier continuation exhibited lower manually assessed quality despite reduced context. These observations demonstrate substantial resource savings in noisy tool-use trajectories and identify workload dependence as a central consideration for reversible context management.
