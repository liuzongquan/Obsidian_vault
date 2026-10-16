---
title: "Librarian Agents: Training LLMs to Curate Long-Context Workspaces that Anticipate Future Queries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22273"
tags: ["Librarian代理", "长上下文", "工作区整理"]
---

# Librarian Agents: Training LLMs to Curate Long-Context Workspaces that Anticipate Future Queries

提出Librarian Agents，用强化学习训练构建者智能体预组织文件工作区，BrowseComp-Plus超基线33点。

[阅读原文](https://arxiv.org/abs/2610.22273)

## 内容

arXiv:2610.22273v1 Announce Type: cross
Abstract: Reasoning over long document contexts remains a challenge for large language models (LLMs). Standard retrieval methods are inherently reactive, bottlenecking agents with complex, cross-document reasoning at inference time, while precomputed structures like knowledge graphs often fall short because they rely on rigid heuristics. Instead, can we allow agents to perform anticipatory directed curation: learning to proactively reorganize unstructured corpora prior to inference to efficiently serve diverse future queries. We build on a key asymmetry in modern agentic harnesses (e.g., Claude Code): while LLM agents are adept at navigating existing filesystems to solve an immediate task, they are rarely trained to construct reusable workspaces for future use. To instantiate this capability, we introduce Librarian Agents, a framework in which a builder agent transforms raw documents into a hierarchical filesystem of synthetic files and reference links, which forms a workspace tailored for a downstream answering agent. We formulate workspace construction as a Markov decision process and optimize the builder policy via reinforcement learning to directly maximize downstream answering accuracy. Empirically, Librarian Agents outperforms the strongest retrieval and precomputation baselines by 33 percentage points on BrowseComp-Plus, amortizes upfront construction costs across repeated queries, and generalizes zero-shot to unseen domains on BRIGHT with a 31-point average accuracy improvement.
