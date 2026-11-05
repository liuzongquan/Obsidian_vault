---
title: "Where Search Agents Go Off the Rails: Graph-Grounded Step-Level Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06662"
tags: ["GraphRail", "搜索智能体", "步骤级验证"]
---

# Where Search Agents Go Off the Rails: Graph-Grounded Step-Level Verification

GraphRail把需求、证据与推理结构化为声明图，无需生成式判别器即可验证搜索智能体中间步骤。

[阅读原文](https://arxiv.org/abs/2611.06662)

## 内容

arXiv:2611.06662v1 Announce Type: new
Abstract: Search-augmented reasoning systems can reach correct answers while making errors in intermediate steps. Reliable auditing must check whether evidence $D$ covers the question $Q$, reasoning $T$ addresses $Q$, and $T$ is grounded in $D$. We introduce GraphRail, which represents requirements, evidence, and reasoning as structured claims and compares them without a generative judge or gold answer. Across three multi-hop QA benchmarks and three reasoning frameworks, GraphRail improves error recall over generative verifiers while remaining stable under stochastic extraction. Its diagnoses can also guide online reasoning, providing a traceable way to detect and correct intermediate errors.
