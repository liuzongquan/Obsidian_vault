---
title: "Seen Is Set in Stone: Do LLM Agents Know When Not to Look?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41883"
tags: ["Agent观测", "信息锁", "时间回溯"]
---

# Seen Is Set in Stone: Do LLM Agents Know When Not to Look?

设计可回溯时间的测试台，考察Agent是否意识到读取记录会锁死需改变的事实，多数模型在陷阱记录上失手。

[阅读原文](https://arxiv.org/abs/2611.41883)

## 内容

arXiv:2611.41883v1 Announce Type: new
Abstract: Agent benchmarks assume that observation is safe: reading a record may cost time or money but never removes an option. We test whether language-model agents notice when this fails. In our testbed an agent may read records and then travel back in time once; what it has read stays true, so reading can lock the fact it needs to change. The testbed has 60 audited worlds in three families and an exact solver. DeepSeek Flash rarely reads the trap record; Claude Haiku 5.5, GPT-6 Luna, Claude Sonnet 5.5 and GPT-4o-mini read it in a quarter to three quarters of episodes and lose success. The first three play optimally without the lock, still read the records they need, and after a trap read almost always give up the locked change or attempt it saying it will fail. A one-sentence reminder in the rule removes a third to a half of their trap reads; the same reminder on every record removes most, as much as notes naming what each record locks. These models can work out what a record locks but do so reliably only when reminded at each record. No intervention helps GPT-4o-mini. The effect persists under a reworded rule.
