---
title: "Layer-Level Control of Language Model Execution in Agent Frameworks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29519"
tags: ["层级控制", "Agent框架", "延迟降15%"]
---

# Layer-Level Control of Language Model Execution in Agent Frameworks

提出向Agent运行时暴露中间层状态与层级执行控制，两模型对延迟降约15%和11%。

[阅读原文](https://arxiv.org/abs/2611.29519)

## 内容

arXiv:2611.29519v2 Announce Type: replace
Abstract: Agent frameworks typically orchestrate language models through prompt-and-response interfaces. We propose a harness design that exposes intermediate model states and layer-level execution controls to the agent runtime. By connecting state collection, policy fitting, and execution, the design enables policies to allocate computation within and across models based on intermediate states. We demonstrate the approach with a prototype that learns stitching bridges and state-conditioned execution policies from paired model states, then applies them during inference to select among continue, exit, and stitch. For dispatcher supervision, we select the least-computation action whose full-vocabulary next-token prediction matches the source model's full-depth prediction, using continue when neither early action matches. We train these components on a frozen proxy corpus of 5,000 typed-decision items authored using source texts sampled from WildChat conversations, then evaluate the prototype on JevBench measuring task accuracy, agreement with full-model predictions, and end-to-end latency including runtime overhead. Preliminary results for two model pairs show mean-latency reductions of approximately 15% and 11% while maintaining task accuracy comparable to full-model inference.
