---
title: "Skeleton Coding: Program Structure as Control for AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38214"
tags: ["代码骨架", "Skeleton编程", "Agent控制"]
---

# Skeleton Coding: Program Structure as Control for AI Agents

提出人与Agent共同指定程序结构骨架，平均测试误差相对降低48.4%，实现成本降低15–26倍。

[阅读原文](https://arxiv.org/abs/2610.38214)

## 内容

arXiv:2610.38214v2 Announce Type: replace-cross
Abstract: Coding agents are typically provided end-to-end behavioral specifications that the code they produce should satisfy, such as tests and input-output examples. How many such specifications must users provide, and which ones, for the agent to implement a program that fulfills their intent? We argue that this cannot be determined a priori, because it depends on the structure of the implementation, which is left to the agent to decide. An agent first commits to a structure - that is, a decomposition into data types, modules, and functions - which fixes a class of candidate programs; behavioral specifications then select a program within that class. A set of tests that suffices for one structure may leave another underdetermined, requiring different edge cases or exponentially more examples. Since the structure is chosen by the agent, users cannot ensure their specification is complete without reverse-engineering such structure from thousands of lines of generated code. To address this issue, we introduce Skeleton Coding, a process in which humans jointly specify the structure in high-level, code-like format, alongside behavioral specifications for the desired outcome. Theoretically, we model AI-assisted coding as a control problem, and show that skeletons can reduce exponentially the number of tests users must supply to steer an agent toward an acceptable program. Empirically, across four models and three benchmarks, the best-performing skeleton specifications reduce mean test error by 48.4% relative to the best end-to-end behavioral specifications. Even when the agent can query a complete reference implementation, adding a skeleton reduces mean test error relatively by up to 27%. Skeletons also narrow the average gap between small and large models by about 52.4% while lowering implementation cost by 15-26x, and reduce code erosion by 24.7% on average.
