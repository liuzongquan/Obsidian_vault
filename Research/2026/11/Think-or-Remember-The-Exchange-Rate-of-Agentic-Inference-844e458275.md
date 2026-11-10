---
title: "Think or Remember: The Exchange Rate of Agentic Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10982"
tags: ["Agentic推理", "上下文成本", "缓存复用"]
---

# Think or Remember: The Exchange Rate of Agentic Inference

建立agent推理成本模型，给出思考与记忆的交换率，量化丢弃历史推理的代价。

[阅读原文](https://arxiv.org/abs/2611.10982)

## 内容

arXiv:2611.10982v1 Announce Type: cross
Abstract: Agents built on reasoning models resend their growing transcript at every call. Two transacting parties, not the model, decide what that costs: the client keeps or edits messages; the server decides whether earlier reasoning returns in the prompt and what its cache reuses. We define a cost model whose counts match an instrumented engine exactly; the architecture charges $c$ per token processed and $\beta$ per pair attended. Their ratio $P^\*=c/\beta$ is an exchange rate between thinking and remembering: per token, processing dominates below this context length, a thinking regime, and attention above it, a memory regime. A policy change has a mechanical cost, incurred even if the agent writes the same tokens, and a behavioral one: it writes different tokens, changing cost and outcome. Serving alone can flip which policy is cheaper: on recorded Qwen3-8B ScienceWorld runs, dropping earlier reasoning costs 1.74 times keeping it when the server reuses generated states and 0.34 times when it reuses nothing. In live reruns, dropping it cuts correct HotpotQA answers by 9-23 percentage points on four models, at lower point-estimate cost. Comparing context policies means comparing systems: architecture and serving set the cost of the history kept and the work it induces.
