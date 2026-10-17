---
title: "AlphaDiana: A Measurement System for Agents in Verifiable Reasoning Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20675"
tags: ["AlphaDiana", "Harness评测", "Agent测量"]
---

# AlphaDiana: A Measurement System for Agents in Verifiable Reasoning Tasks

论文提出 AlphaDiana 测量系统，发现 harness 并不稳定提升推理准确率，技能提示与保留历史均不可靠增益。

[阅读原文](https://arxiv.org/abs/2610.20675)

## 内容

arXiv:2610.20675v1 Announce Type: new
Abstract: Agents pair reasoning models with harnesses that organize model calls, execute tools, load skill instructions, and retain history in memory. Understanding agent performance requires linking execution conditions to outcomes, behavior, and resource use. We introduce AlphaDiana, a measurement system with modular interfaces for datasets, agents, environments, and scorers. It preserves harness-native control loops while controlling file reuse and memory retention separately. AlphaDiana supports macro analyses of complete agents and micro interventions on agent components such as tools, skills, and memory under matched conditions. We study three open-source models and three open-source harnesses on five answer-based benchmarks, with two models also tested on two interactive benchmarks. We find that harnesses do not consistently improve the accuracy of reasoning: gains on questions unsolved by the model alone can be outweighed by losses on questions it answers correctly without tools. This inconsistency extends to component interventions: neither skill guidance nor retained history reliably improves accuracy. Behavior and output-token use must be assessed with correctness: low token entropy can accompany wrong answers, and less output per execution can mean more output tokens per correct answer when accuracy falls. AlphaDiana links answer correctness and execution status to traces and resource records for comparing agents and diagnosing failures under shared task and resource policies.
