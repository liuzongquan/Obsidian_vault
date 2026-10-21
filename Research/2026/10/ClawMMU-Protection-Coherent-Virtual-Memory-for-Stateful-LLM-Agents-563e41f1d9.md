---
title: "ClawMMU: Protection-Coherent Virtual Memory for Stateful LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28093"
tags: ["ClawMMU", "Agent记忆", "权限隔离"]
---

# ClawMMU: Protection-Coherent Virtual Memory for Stateful LLM Agents

提出ClawMMU保护层，为Agent记忆标注所有者、作用域、来源与权限，在内容进入上下文、落盘、取回及触发工具调用时校验，使记忆攻击转化为可拦截的保护故障。

[阅读原文](https://arxiv.org/abs/2610.28093)

## 内容

arXiv:2610.28093v1 Announce Type: cross
Abstract: AI agents keep long-term memory, much of which comes from web pages and tool results. Agent harnesses, the software that runs the model, do not record who may act on this memory, so an instruction hidden in a fetched page can be treated as the user's own instruction. We propose ClawMMU, a protection layer that labels every piece of memory with its owner, scope, origins, and authority. ClawMMU checks these labels whenever content enters the model's context, is written to storage, returns from storage, or drives a tool call. Its central rule is that information may rise in authority, but authority never lifts itself. Because the checks depend on where content came from, not on what it says, memory attacks become classical protection faults that the harness stops even when the model is fooled.
