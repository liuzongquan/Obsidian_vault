---
title: "Towards Faithful Agentic XAI: A Verification Method and an Open-World Benchmark for Better Model Faithfulness"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27879"
tags: ["FAX", "可解释AI", "忠实性验证"]
---

# Towards Faithful Agentic XAI: A Verification Method and an Open-World Benchmark for Better Model Faithfulness

提出FAX将解释拆分为论断并用忠实工具核验，在CRAFTER-XAI-Bench上把仿真忠实度从0.20提升至0.46。

[阅读原文](https://arxiv.org/abs/2605.27879)

## 内容

arXiv:2605.27879v2 Announce Type: replace
Abstract: Explainable AI (XAI) helps users interpret model behavior and identify potential faults. Agentic XAI systems use Large Language Models (LLMs) to make explanations more accessible through natural-language interaction, but they can also produce plausible yet unfaithful explanations. This risk arises because unreliable XAI outputs for complex models can be amplified by LLMs and mislead users. We propose Faithful Agentic XAI (FAX), a verification method that improves the faithfulness of Agentic XAI explanations. FAX decomposes draft explanations into claims and tests them with inherently faithful tools that query the target model directly, filtering unsupported or contradicted claims before final generation. We also introduce CRAFTER-XAI-Bench, an open-world reinforcement learning benchmark with complex policies, diverse goals, and challenging scenarios for assessing model-specific faithfulness. On CRAFTER-XAI-Bench, FAX improves simulation faithfulness from 0.20 for the strongest baseline to 0.46 while maintaining high informativeness, relevance, and fluency. On three tabular benchmarks, FAX performs competitively with prior Agentic XAI baselines, but our analysis shows that these settings can conflate task accuracy with model-specific faithfulness. These findings show that explicit verification is essential for faithful Agentic XAI and that faithfulness benchmarks must be designed to test explanations against the behavior of the target model itself.
