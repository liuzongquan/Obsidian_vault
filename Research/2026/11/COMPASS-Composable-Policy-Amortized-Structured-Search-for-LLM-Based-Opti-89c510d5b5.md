---
title: "COMPASS: Composable Policy-Amortized Structured Search for LLM-Based Optimization Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12060"
tags: ["COMPASS", "优化建模", "模板检索"]
---

# COMPASS: Composable Policy-Amortized Structured Search for LLM-Based Optimization Modeling

COMPASS把优化建模模板检索建模为DAG上的序贯决策，用深度Q网络学习可复用遍历策略，复杂问题增益最大。

[阅读原文](https://arxiv.org/abs/2611.12060)

## 内容

arXiv:2611.12060v1 Announce Type: new
Abstract: Large language models offer a promising technique for translating natural-language optimization problems into solver code, but their reliability remains constrained by the quality of template retrieval. While recent structured methods improve over flat prompting through hierarchical taxonomy search, their traversal rules remain fixed or LLM-driven at inference time, leaving retrieval unable to improve from past successes and failures. This motivates treating template retrieval as a policy that can be learned from modeling experience, rather than as a static inference-time rule. We propose COMPASS, a policy-amortized framework for retrieving optimization templates in LLM-based solver modeling, which represents the template library as a directed acyclic graph and formulates retrieval as a sequential decision process over template nodes. A deep Q-network learns a reusable traversal policy from template-level judgments and execution feedback, reducing reliance on fixed heuristic traversal through feedback-driven graph navigation. To support extensible retrieval, COMPASS embeds problem descriptions and template nodes in a shared semantic space, allowing newly inserted templates to be scored from their text descriptions without redefining the action space. Experiments across multiple LLM backbones and optimization-modeling benchmarks demonstrate that COMPASS consistently improves over heuristic structured retrieval, with the largest gains on complex and mixed-category problems.
