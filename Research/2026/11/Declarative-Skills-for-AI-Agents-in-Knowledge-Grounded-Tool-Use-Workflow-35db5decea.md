---
title: "Declarative Skills for AI Agents in Knowledge-Grounded Tool-Use Workflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.06923"
tags: ["声明式技能", "工具调用", "客服智能体"]
---

# Declarative Skills for AI Agents in Knowledge-Grounded Tool-Use Workflows

比较声明式技能、状态机与无脚手架智能体在客服工具调用中的表现，分析检索质量影响。

[阅读原文](https://arxiv.org/abs/2606.06923)

## 内容

arXiv:2606.06923v2 Announce Type: replace
Abstract: We study how orchestration affects tool-using large language model (LLM) agents in customer-service workflows over an unstructured knowledge base, comparing a declarative agent that reads natural-language skill files, an imperative agent built on a state machine, and an unscaffolded baseline. The three are formalized as policy classes within one decentralized partially observable Markov decision process and evaluated on a complete design of five models, two retrieval regimes, and three agents, with paired tests. Averaged over all conditions, orchestration does not improve task success. The effect, however, depends on the quality of the agent's observation channel. Under perfect retrieval, skill files are neutral-to-negative on four of the five models; under embedding retrieval they are neutral-to-positive on four of the five. On the tasks where baseline and scaffold disagree, the declarative win rate rises from 42.4% to 62.7% (p = 0.016), and the same interaction is present for the state machine (p = 0.003). Orchestration thus substitutes for information the agent lacks rather than supplementing information it has. Since deployed systems never attain perfect retrieval, the regime in which skill files help is the realistic one. Skill files also improve write-argument accuracy in all ten conditions (p = 0.002) without improving end-to-end success, and reduce unauthorized writes only where a compliance gap exists. The state machine lowers task success on four of the five models, and its verification gate is phase routing that misclassification can bypass. Enforcing the same precondition at the tool-execution layer eliminates unauthorized writes while preserving task success.
