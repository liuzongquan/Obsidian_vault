---
title: "Layer-Level Control of Language Model Execution in Agent Frameworks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29519"
tags: ["层级控制", "Agent框架", "推理加速"]
---

# Layer-Level Control of Language Model Execution in Agent Frameworks

论文提出向Agent运行时暴露模型中间状态与层级执行控制，原型在保持准确率的同时平均延迟降低约15%。

[阅读原文](https://arxiv.org/abs/2611.29519)

## 内容

arXiv:2611.29519v1 Announce Type: new
Abstract: Agent frameworks typically orchestrate language models through prompt-and-response interfaces. We propose a harness design that exposes intermediate model states and layer-level execution controls to the agent runtime. By connecting state collection, policy fitting, and execution, the design enables policies to allocate computation within and across models based on intermediate states. We demonstrate the approach with a prototype that learns stitching bridges and state-conditioned execution policies from paired model states, then applies them during inference to select among continue, exit, and stitch. For dispatcher supervision, we select the least-computation action whose full-vocabulary next-token prediction matches the source model's full-depth prediction, using continue when neither early action matches. We train these components on a frozen proxy corpus of 5,000 typed-decision items authored using source texts sampled from WildChat conversations, then evaluate the prototype on JevBench measuring task accuracy, agreement with full-model predictions, and end-to-end latency including runtime overhead. Preliminary results show an approximately 15% reduction in mean latency while maintaining task accuracy comparable to full-model inference.
