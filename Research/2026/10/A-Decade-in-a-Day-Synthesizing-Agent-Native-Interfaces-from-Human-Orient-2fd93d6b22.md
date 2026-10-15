---
title: "A Decade in a Day: Synthesizing Agent-Native Interfaces from Human-Oriented Software Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15765"
tags: ["ANIS", "智能体原生接口", "桌面软件"]
---

# A Decade in a Day: Synthesizing Agent-Native Interfaces from Human-Oriented Software Evolution

提出从已安装应用能力合成智能体原生接口的ANIS框架，原子接口提升成功率3.8个百分点并减少约73%在线token。

[阅读原文](https://arxiv.org/abs/2610.15765)

## 内容

arXiv:2610.15765v1 Announce Type: cross
Abstract: Large language model agents are emerging as an important new class of users of desktop applications. However, existing desktop interfaces were designed for human end users or application developers, leaving agents to interpret visual controls or discover and compose low-level software operations. This mismatch can hinder even capable agents, yet it remains unclear what interface properties make desktop software easier for agents to use. To study this question, we treat software evolution as a natural source of interface variation and introduce DeskIF-Bench, a benchmark of 255 artifact-verified tasks across six desktop applications. By holding the task, agent, and verifier fixed while varying the software release, we measure how interface changes affect agent performance. Across two models and six applications, the newest release consistently outperforms the oldest. Trajectory analysis identifies three relevant interface properties: discoverability, granularity, and observability. Guided by these properties, we develop ANIS, a framework that synthesizes agent-native interfaces from the capabilities of installed applications. On an expanded evaluation of 368 tasks across eight applications, atomic interfaces improve success over native SDK use by 3.8 and 3.5 percentage points with DeepSeek V4 Flash and Claude Haiku 4.5, respectively, while reducing online token usage by approximately 73%. Goal-level commands further raise success to 74.5% and 67.4%, respectively.
