---
title: "SWE-Team-Bench: Benchmarking Coding-Agent Teams over Personal Workspaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38759"
tags: ["SWE-Team", "多Agent协作", "个人工作区"]
---

# SWE-Team-Bench: Benchmarking Coding-Agent Teams over Personal Workspaces

提出SWE-Team-Bench，将250个SWE-bench问题改为多Agent团队任务，评估任务成功、流程与约束满足。

[阅读原文](https://arxiv.org/abs/2611.38759)

## 内容

arXiv:2611.38759v1 Announce Type: new
Abstract: Coding-agent benchmarks score a single agent's patch, yet in software organizations a change ships only after the right people review, approve, and test it, and each of them holds facts and constraints that the implementer cannot see. We introduce SWE-Team-Bench, a benchmark of 250 scenarios that recast SWE-bench issues as team tasks over personal workspaces. In each scenario, four or five language-model agents act for different users and must resolve the issue while evidence, tools, and approval authority are split across those users' private files, databases, and policies. Scenarios cover five ownership archetypes, from routine code review to changes that span several components. Every run is scored on three axes that never gate one another: task success under the official SWE-bench harness, completion of the required workflow, and satisfaction of owner constraints. Experiments with frontier agents show that distributed ownership remains hard. Teams often carry a patch through review, scoped approval, and testing only for the official harness to reject it, while some correct patches come from runs that never complete the workflow, so neither axis can stand in for the other. Failures also concentrate where an owner's evidence is incomplete: when a gate owner cannot verify a change, some teams wait until their turn budget runs out while others ship without the sign-off, and changes that span several components clear the workflow far more often than they pass the tests.
