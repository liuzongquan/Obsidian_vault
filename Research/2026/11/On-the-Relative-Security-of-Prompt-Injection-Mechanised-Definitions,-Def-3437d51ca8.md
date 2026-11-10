---
title: "On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11506"
tags: ["提示注入", "相对安全", "Isabelle/HOL"]
---

# On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents

提出PlanTERS以参考智能体定义相对安全，机械化证明首次读取不可信内容即撤销可注入工具可保证相对安全。

[阅读原文](https://arxiv.org/abs/2611.11506)

## 内容

arXiv:2611.11506v1 Announce Type: cross
Abstract: An LLM agent that reads untrusted content, such as an email or a web page, may follow instructions hidden in it. Noninterference is too strong for such agents, since a useful agent lets untrusted content influence what it does and may disclose the user's data by design, and declassification needs a release policy written for each task. We instead state security relative to a reference agent, which runs the same plan under the same runtime monitor with a model that never obeys untrusted content. An agent is relatively secure if every leak it has is a leak the reference already has.
Our framework, PlanTERS, instantiates relative security, a notion from speculative execution, with a small agent language in which the attacker chooses how the model follows instructions, a composition with runtime monitors, and attacker models that differ in what they observe. A fence theorem shows that revoking injectable tools at the first untrusted read, and never granting them back, makes every plan relatively secure at the event level on finite runs, for every model behaviour in which each injection is a single call and the model obeys on a schedule fixed in advance; with a fairness condition, this extends to possibly infinite runs. We prove or refute relative security for agents with fences, budgets, approvals, loops and dual LLMs, in Isabelle/HOL.
