---
title: "AgentMem: Agent-Side Memory with Steerable Action Models in Long-Horizon Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.11308"
tags: ["AgentMem", "长程操作", "记忆接口"]
---

# AgentMem: Agent-Side Memory with Steerable Action Models in Long-Horizon Manipulation

提出记忆多模态代理加可引导动作模型的AgentMem，在四个仿真基准42个任务与三个真机任务族上验证语义记忆与视觉证据互补。

[阅读原文](https://arxiv.org/abs/2609.11308)

## 内容

arXiv:2609.11308v3 Announce Type: replace-cross
Abstract: In long-horizon robot manipulation, memory is more than a record of the past: it is an evolving basis for present action and future decisions. This raises two related questions: what information should be carried forward for future decisions, and how should its implications be communicated for current action? We study both with AgentMem, a recurrent system connecting a memory-bearing multimodal agent to a steerable action model. The agent maintains selected visual keyframes, issued subgoals, and compact facts, while conveying its current decision through subgoal language and optional image-space targets. The action model executes these commands from current RGB observations and robot state, without receiving episode history. This explicit interface allows us to vary memory inputs and command interfaces separately. Controlled ablations show that semantic records recover much of the benefit of persistent memory, while historical visual evidence provides complementary gains. Memory and steering reinforce each other: steering yields substantially larger gains with persistent history, and memory provides greater benefits through the steerable interface. Under a shared training recipe, \method achieves consistently strong performance across 42 tasks in four simulation benchmarks (RoboMME, RMBench, LIBERO-Mem, and RoboDojo-Mem), with further evaluation on three real-robot task families. Code and videos: agent-mem-action-model.github.io.
