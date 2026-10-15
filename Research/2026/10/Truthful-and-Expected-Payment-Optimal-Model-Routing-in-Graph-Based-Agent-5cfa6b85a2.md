---
title: "Truthful and Expected-Payment-Optimal Model Routing in Graph-Based Agentic Workflows"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19316"
tags: ["模型路由", "机制设计", "Agent工作流"]
---

# Truthful and Expected-Payment-Optimal Model Routing in Graph-Based Agentic Workflows

将图式Agent工作流的模型路由建模为单参数采购拍卖，提出STAR机制保证诚实报价并最小化用户期望总支付。

[阅读原文](https://arxiv.org/abs/2610.19316)

## 内容

arXiv:2610.19316v1 Announce Type: cross
Abstract: Assigning routine tasks to cheaper large language model (LLM) providers can reduce generation cost, but switching providers may require processing accumulated context again. Keeping dependent tasks with the same provider can instead reuse eligible context. Graph-based workflows therefore couple routing decisions across tasks. Independent providers may also privately know their real-time unit costs and strategically misreport them. We formulate this routing problem as a single-parameter procurement auction and propose STAR (Strategy-proof Topology-aware Agent Routing), which minimizes virtual-cost-weighted graph workloads. Its allocation rule and payments, computed by integrating workload over possible cost reports, make truthful reporting utility-maximizing regardless of other providers' reports and cover each truthful provider's execution cost. With independent cost distributions and non-decreasing virtual costs, STAR additionally minimizes the user's expected total payment to providers. Controlled synthetic experiments separate the execution-cost benefit of topology awareness from the payment benefit of virtual-cost optimization: the former grows with fan-out and transferred payload, while the latter increases gradually along the tested prior-shape heterogeneity path. A paired sensitivity study quantifies how payment savings vary with prior misspecification while strategy-proofness is preserved.
