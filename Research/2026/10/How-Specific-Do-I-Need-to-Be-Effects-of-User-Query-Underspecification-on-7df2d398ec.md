---
title: "How Specific Do I Need to Be? Effects of User Query Underspecification on Deep Research Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39413"
tags: ["深度研究智能体", "查询欠明确", "搜索行为"]
---

# How Specific Do I Need to Be? Effects of User Query Underspecification on Deep Research Agents

提出UNDERSPEC-DR，发现查询欠明确显著降低深度研究智能体答案质量，搜索更依赖训练先验。

[阅读原文](https://arxiv.org/abs/2610.39413)

## 内容

arXiv:2610.39413v1 Announce Type: new
Abstract: Deep research agents (DRAs) conduct long-horizon reasoning, search, and literature synthesis to provide long-form answers to complex, domain-specific questions. These agents are typically trained and evaluated on fully specified user queries. However, real-world user queries can often be underspecified. We introduce UNDERSPEC-DR, a framework for systematically evaluating how underspecified queries affect agents' final answer quality and intermediate search behavior. Across three DRAs we evaluated, underspecification substantially reduces how well DRA's answers fulfill users' information needs, even though they remain grounded in cited evidence. Our analysis of intermediate search behavior suggests a possible explanation: DRAs conduct broader searches that draw less on the original user query but rely more on their learned prior during training, which can be misaligned with users' intent. Our findings reveal the vulnerability of current DRAs to underspecified user queries and inform future efforts to build DRAs that proactively recognize when additional user input is needed to reliably complete deep research tasks.
