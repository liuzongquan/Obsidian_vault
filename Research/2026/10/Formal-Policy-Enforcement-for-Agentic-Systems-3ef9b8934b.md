---
title: "Formal Policy Enforcement for Agentic Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.16708"
tags: ["运行时监控", "Datalog", "Agent安全"]
---

# Formal Policy Enforcement for Agentic Systems

提出基于Datalog策略与运行时事件图的智能体安全方法，在动作执行前判定并阻断违规行为。

[阅读原文](https://arxiv.org/abs/2602.16708)

## 内容

arXiv:2602.16708v4 Announce Type: replace-cross
Abstract: As agentic computing systems grow increasingly popular, they raise serious security concerns due to their susceptibility to various attacks. While prior research efforts aim to mitigate these concerns, they are often too coarse-grained and offer no formal correctness guarantees. In this work, we present a novel approach to agentic security based on runtime monitoring. Our method allows the user to specify their intended policy in Datalog and enforces the specified policy at runtime by constructing event graphs. When an agent is about to execute an action such as a tool call, our approach determines whether the action would violate the policy in light of the current system state and the history of past events. The action is then blocked or permitted accordingly. We implemented our approach and evaluated it across multiple benchmarks, demonstrating its merits in real-world settings. We view this work as a step towards agentic systems that are provably safe and secure.
