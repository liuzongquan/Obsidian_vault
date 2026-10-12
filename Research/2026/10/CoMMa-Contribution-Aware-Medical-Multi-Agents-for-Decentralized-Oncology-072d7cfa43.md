---
title: "CoMMa: Contribution-Aware Medical Multi-Agents for Decentralized Oncology Decision Support"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.09159"
tags: ["CoMMa", "医疗多智能体", "贡献度聚合"]
---

# CoMMa: Contribution-Aware Medical Multi-Agents for Decentralized Oncology Decision Support

提出去中心化医疗多智能体框架CoMMa，按贡献度聚合肿瘤决策，在多中心真实数据上验证泛化性。

[阅读原文](https://arxiv.org/abs/2602.09159)

## 内容

arXiv:2602.09159v3 Announce Type: replace
Abstract: Recent multi-agent frameworks have shown promise for oncology decision support, yet most assume centralized data access and rely on prompt-based assignment, limiting their applicability in privacy-sensitive clinical settings. We propose Contribution-Aware Medical Multi-Agents (CoMMa), a decentralized LLM-agent framework where specialists operate on partitioned clinical data streams. Unlike prior approaches that share inputs across agents, CoMMa enforces data decentralization to include stronger role specialization and further enhances this via agent-specific finetuning. To enable reliable and interpretable coordination, we introduce a contribution-aware aggregation mechanism that replaces stochastic, narrative-based reasoning with deterministic embedding projections to approximate each agent's marginal utility. This yields explicit credit assignment over agents, providing a stable and interpretable decision pathway aligned with clinical requirements. We evaluate CoMMa on multiple oncology benchmarks, including real-world multidisciplinary tumor board datasets from large academic hospitals in North America and East Asia, as well as public datasets, demonstrating strong performance and generalization across heterogeneous clinical settings.
