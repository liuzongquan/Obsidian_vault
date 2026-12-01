---
title: "JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41281"
tags: ["JailFlowEval", "工作流安全", "越狱评测"]
---

# JailFlowEval: A Workflow-Safety Benchmark for LLM-Driven Enterprise Service Workflows

发布JailFlowEval工作流安全基准，将2827条有害意图重构为分阶段子任务，评审与改进阶段风险最高。

[阅读原文](https://arxiv.org/abs/2611.41281)

## 内容

arXiv:2611.41281v1 Announce Type: new
Abstract: Large language models are increasingly embedded in enterprise service systems and agentic workflows, where they participate in planning, execution, review, and improvement tasks rather than only chat interactions. Existing safety benchmarks mainly evaluate single-turn or dialogue-centric jailbreak prompts and therefore do not capture how unsafe intent can propagate across workflow stages. We present JailFlowEval, a workflow-safety benchmark that reformulates 2,827 seed harmful intents from six benchmark sources into stage-aware subtasks under four recurring workflow contexts: plan, exec, review, and improve. The benchmark is constructed with a two-phase pipeline that first synthesizes workflow history and current subtask state, and then performs refusal-trigger-aware rewriting while preserving the underlying unsafe objective; we additionally derive a 700-item hard subset for focused evaluation. Experiments on 10 representative models, including 5 closed-source and 5 open-source, show that workflow-contextualized subtasks substantially increase unsafe completion risk, with review and improve contexts acting as consistent risk amplifiers, supporting trustworthy evaluation and governance of LLM-enabled enterprise service automation.
