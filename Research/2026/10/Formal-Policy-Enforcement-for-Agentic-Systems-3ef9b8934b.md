---
title: "Formal Policy Enforcement for Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.16708"
tags: ["Agent安全", "运行时监控", "Datalog策略"]
---

# Formal Policy Enforcement for Agentic Systems

提出基于运行时监控和Datalog策略的智能体安全方法，用事件图在执行工具调用前判断是否违反策略并阻止。

[阅读原文](https://arxiv.org/abs/2602.16708)

## 内容

arXiv:2602.16708v4 Announce Type: replace-cross
Abstract: As agentic computing systems grow increasingly popular, they raise serious security concerns due to their susceptibility to various attacks. While prior research efforts aim to mitigate these concerns, they are often too coarse-grained and offer no formal correctness guarantees. In this work, we present a novel approach to agentic security based on runtime monitoring. Our method allows the user to specify their intended policy in Datalog and enforces the specified policy at runtime by constructing event graphs. When an agent is about to execute an action such as a tool call, our approach determines whether the action would violate the policy in light of the current system state and the history of past events. The action is then blocked or permitted accordingly. We implemented our approach and evaluated it across multiple benchmarks, demonstrating its merits in real-world settings. We view this work as a step towards agentic systems that are provably safe and secure.
