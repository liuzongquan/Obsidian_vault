---
title: "Omni-InteractScope: Benchmarking Proactive and Agentic Interaction in Continuous Omnimodal Streams"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35439"
tags: ["Omni-InteractScope", "全模态流", "主动交互"]
---

# Omni-InteractScope: Benchmarking Proactive and Agentic Interaction in Continuous Omnimodal Streams

发布1479条全模态流交互基准，12个模型工具调用准时率不超40%，提醒召回不超23%。

[阅读原文](https://arxiv.org/abs/2610.35439)

## 内容

arXiv:2610.35439v1 Announce Type: cross
Abstract: Omnimodal large language models (Omni-LLMs) are increasingly expected to assist users while observing continuous audiovisual streams. However, existing evaluations provide limited insight into how reliably these models connect stream evidence and user needs to timely, sustained interventions. We introduce \textbf{Omni-InteractScope}, a benchmark of 1,479 human-annotated, cross-reviewed interactions with 1,790 temporal targets across eight task groups. It links input modalities, event triggers, intervention types, and user needs, covering event-timed tool invocation and query-free assistance alongside notifications, warnings, state tracking, and continuous responses. Our experimental results on the proposed benchmark reveal three critical limitations of current Omni-LLMs: (1) \textbf{Timely tool invocation remains unreliable}: all 12 evaluated models produce an on-time first response for at most 40\% of tool-invocation targets, and joint timing-and-tool accuracy reaches at most 32.0\%. (2) \textbf{Query-free reminders remain poorly covered}: all evaluated models achieve lower timely reference-target recall on query-free reminders than on explicit questions, measured on their respective target sets. Reminder recall never exceeds 23.0\%. (3) \textbf{End-to-end guidance coverage remains limited}: nine models cover none of the 26 guidance sequences in full, and the remaining three cover only one to three sequences each. Targeted controls further show that tool-invocation scores alone do not establish event grounding and that reminder coverage depends on response history and frequency. These findings motivate developing and evaluating streaming assistants for timely action, initiative under general user needs, and coverage of entire response sequences.
