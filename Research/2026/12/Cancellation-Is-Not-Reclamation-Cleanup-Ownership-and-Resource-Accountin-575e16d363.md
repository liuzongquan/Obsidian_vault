---
title: "Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04803"
tags: ["Agent评测", "容器泄漏", "资源核算"]
---

# Cancellation Is Not Reclamation: Cleanup Ownership and Resource Accounting in Software-Agent Evaluation

通过OpenSandbox对照实验复现软件智能体取消任务后容器仍被保留的问题，并提出执行环境核算检查清单。

[阅读原文](https://arxiv.org/abs/2612.04803)

## 内容

arXiv:2612.04803v1 Announce Type: cross
Abstract: Software-agent evaluation depends on execution environments that preserve task state, release resources after interruption, and expose interpretable costs. We compare 15 execution components and eight measurement cases using an operation-level contract record that connects observed events and resource boundaries to engineering decisions. A controlled OpenSandbox Docker study independently reproduces and extends previously reported cancellation retention. In 18 main trials, all 12 normal-destroy and known-ID controls issued SDK deletion and showed container absence at the first post-return check. All six creates cancelled after backend acceptance but before ID delivery retained containers beyond 30 seconds. Finite-lifetime targets were reclaimed by expiry; manual-lifetime targets were removed administratively after observation. A separate default-lifetime check measured expiry reclamation around 600 seconds. The comparison also shows how faster acquisition can accompany greater reserved capacity, and why rollout speedup differs from full-cycle speedup. A six-field checklist connects these findings to evaluation validity, task success, lifecycle events, and resource accounting for software-agent harnesses.
