---
title: "Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36559"
tags: ["Reinforcement Building", "漏洞修复", "智能体框架"]
---

# Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents

自动迭代优化防御智能体harness，三模型修复成功率中位提升77%，SEC-bench超ContraFix 21%。

[阅读原文](https://arxiv.org/abs/2611.36559)

## 内容

arXiv:2611.36559v2 Announce Type: replace-cross
Abstract: Large language model (LLM) agents have become capable of discovering and exploiting vulnerabilities in real-world software with limited human intervention, which widens an asymmetry that already favors attackers. Defenders therefore need markedly better repair agents to keep up with the growing number of discovered vulnerabilities. Specialized multi-agent harnesses have been shown to improve repair agents, but they are often crafted for a specific model and do not necessarily transfer to other models. Given the pace at which new models are released, rebuilding a harness by hand for each of them appears impractical.
We present Reinforcement Building (RB), a framework that automatically builds the harness of a defensive agent for a given model. In each round, RB runs the current harness on training vulnerabilities and grades every patch with an execution oracle. An optimizer model then proposes edits to its agents, tools, delegation edges and memory, and a validation gate keeps them only if they strictly improve the harness. Without updating any weights, RB improves the repair success rate of three open-weight models on three held-out benchmarks by a median of 77% relative to the base harness. On SEC-bench, it outperforms ContraFix, the state-of-the-art harness builder for vulnerability repair, by 21% relative on both Gemma-4 models. Compared with reinforcement learning with verifiable rewards (RLVR) on the same data, RB needs 7.4 times fewer training episodes to reach the same success rate on Gemma-4-31B.
