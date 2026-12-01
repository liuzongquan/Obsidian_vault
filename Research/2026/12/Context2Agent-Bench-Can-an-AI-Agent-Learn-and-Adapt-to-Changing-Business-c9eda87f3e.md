---
title: "Context2Agent Bench: Can an AI Agent Learn and Adapt to Changing Business Context?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40555"
tags: ["C2A Bench", "Agent上下文", "客服基准"]
---

# Context2Agent Bench: Can an AI Agent Learn and Adapt to Changing Business Context?

发布Context2Agent基准，含668工单与6阶段政策变更，发现多数失败发生在运行时而非构建阶段。

[阅读原文](https://arxiv.org/abs/2611.40555)

## 内容

arXiv:2611.40555v1 Announce Type: new
Abstract: Most agent benchmarks assume organizational knowledge is static, cleanly documented, and handed directly to a runtime agent. In real customer-support operations, someone must first turn thousands of scattered documents and chats into a working agent and keep it accurate as business policies change. We introduce Context2Agent (C2A) Bench, a benchmark of 668 support tickets and 14 simulated customer behaviors. In it, a builder agent turns noisy company records into a support agent, then updates it in place across six policy stages. Deterministic checks score each ticket's outcome, and every failure is attributed to the builder or the support agent. Across 15,571 multi-turn conversations, most failures occur at runtime even when the built agent already holds the required rule. Read-only shell exploration consistently outperforms retrieval indexes, while compiled wikis halve serving cost and handle rule changes far better than raw documents. Finally, undocumented policy gaps and customer self-corrections cause severe failures across every model. We release our benchmark, built agents, and interaction traces to advance research on continuous context adaptation. Website: https://c2abench.com/ Code: https://github.com/c2a-bench/c2a-bench Data: https://huggingface.co/datasets/observeai/c2a-bench
