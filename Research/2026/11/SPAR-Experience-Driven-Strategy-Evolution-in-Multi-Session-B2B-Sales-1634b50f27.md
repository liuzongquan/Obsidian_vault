---
title: "SPAR: Experience-Driven Strategy Evolution in Multi-Session B2B Sales"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01695"
tags: ["SPAR", "B2B销售", "策略演化"]
---

# SPAR: Experience-Driven Strategy Evolution in Multi-Session B2B Sales

提出SPAR自演化销售策略框架，在1688超20万商家A/B测试中转化率提升15.8%，高意向商家增长35.8%。

[阅读原文](https://arxiv.org/abs/2611.01695)

## 内容

arXiv:2611.01695v1 Announce Type: new
Abstract: B2B outbound sales involves high transaction values and relationship-based trust, so closing a deal typically requires multiple rounds of outreach building on prior context. Existing LLM-based sales agents operate within single sessions and cannot carry forward context or refine strategies from experience. Methods that do learn from experience store lessons as unstructured text and treat all outcomes as equally informative, with no mechanism to distinguish a flawed strategy from an external factor. We propose SPAR, a self-evolving framework that models selling strategies as testable hypotheses and refines them without parameter updates. A double-loop architecture lets an inner loop adapt to individual merchants through episodic memory while an outer loop evolves a shared strategy playbook through causal attribution and hypothesis-driven evolution. In a live A/B test on the 1688 platform with over 200,000 merchants, SPAR achieves +15.8% conversion lift and +35.8% high-intent merchant growth. Human evaluation by domain experts rates SPAR at 4.62 out of 5 on overall sales quality, the highest among all methods.
