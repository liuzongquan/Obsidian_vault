---
title: "Rollback the World, Keep the Reflection: Rollback-Induced Reflection for Long-Horizon LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.18304"
tags: ["RIR", "状态回滚", "长程智能体"]
---

# Rollback the World, Keep the Reflection: Rollback-Induced Reflection for Long-Horizon LLM Agents

提出回滚诱导反思RIR，在恢复到指定历史状态的同时保留被弃轨迹中提炼的可复用经验。

[阅读原文](https://arxiv.org/abs/2609.18304)

## 内容

arXiv:2609.18304v4 Announce Type: replace
Abstract: Large language model (LLM) agents increasingly tackle long-horizon tasks through multi-step environment interaction, yet a single erroneous action can alter subsequent states and observations, causing errors to compound over time. Existing methods either correct the context without repairing altered environment states or restore earlier states while discarding useful experience, making it difficult to both eliminate failure conditions and avoid repeating past mistakes. We argue that reliable recovery should instead be treated as a rollback-boundary control problem that jointly determines when to intervene, where to resume, and what information should survive recovery. Based on this view, we propose Rollback-Induced Reflection (RIR), a unified recovery framework that restores execution to a selected prior state while carrying forward reusable knowledge distilled from the abandoned trajectory to guide subsequent decisions. We further characterize recovery through a unified operator over rollback depth and retained memory, providing a general view of state restoration and knowledge retention. Experiments on three long-horizon benchmarks show that RIR consistently improves average task performance across multiple LLM backbones, with structured reflection memory preserving useful experience and selective rollback enabling efficient recovery.
