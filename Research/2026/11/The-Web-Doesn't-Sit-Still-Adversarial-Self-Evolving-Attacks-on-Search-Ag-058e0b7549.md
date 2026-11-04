---
title: "The Web Doesn't Sit Still: Adversarial Self-Evolving Attacks on Search Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03754"
tags: ["搜索Agent", "自进化攻击", "CREO"]
---

# The Web Doesn't Sit Still: Adversarial Self-Evolving Attacks on Search Agents

提出攻击策略进化与防御缓解双层优化的自进化框架，用对比rollout进化优化暴露搜索代理漏洞，优于静态模板攻击。

[阅读原文](https://arxiv.org/abs/2611.03754)

## 内容

arXiv:2611.03754v1 Announce Type: cross
Abstract: Large Language Models (LLMs) have shown promise for empowering search agents to tackle complex information-seeking tasks. However, since acquiring external information necessitates web search, these agents are highly susceptible to various adversarial attacks (e.g., malicious information injection or stealthy context manipulation). Existing attack strategies inevitably rely on static and human-crafted templates, failing to emulate the dynamic and complex nature of real-world threats. In this paper, we propose an adversarial self-evolution framework that integrates bi-level optimization between the attacker's strategy evolution and the defender's adaptive mitigation, to expose the vulnerabilities of search agents. Specifically, we introduce the Contrastive Rollout Evolutionary Optimization (CREO) method to drive the directional evolution of the attack strategy population via contrastive evolutionary signals. To provide a stable environment for this continuous evolution, we further construct a controlled sandbox and design fine-grained metrics to quantify internal vulnerabilities. Extensive experiments across various multi-hop QA benchmarks and frontier LLMs demonstrate that the proposed framework yields attack efficacy superior to static baselines, underscoring the urgent need to develop more robust defense frameworks.
