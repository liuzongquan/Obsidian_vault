---
title: "AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19422"
tags: ["AgentSafeEvo", "对抗共演化", "Agent安全"]
---

# AgentSafeEvo: Adversarial Co-Evolution for LLM Agent Safety

提出攻防共演化的 agent 安全强化学习框架，并用可学习性引导的任务加权提升鲁棒性。

[阅读原文](https://arxiv.org/abs/2610.19422)

## 内容

arXiv:2610.19422v1 Announce Type: new
Abstract: Large language model (LLM) agents accomplish complex tasks through multi-turn interactions with external tools. However, malicious content embedded in user queries, tool descriptions, or environment observations can manipulate their decisions and induce unsafe actions. Adversarial co-evolution has emerged as an effective approach to strengthening LLM safety, but existing work primarily focuses on language-level safety or indirect prompt injection in web tasks. In this paper, we introduce AgentSafeEvo, a co-evolutionary reinforcement learning framework for agent safety built on an attacker-defender game spanning diverse tasks and attack types. The attacker learns to construct adversarial agent tasks that expose weaknesses in the defender's tool use, while the defender learns to complete tasks safely under these attacks. We further introduce learnability-guided task weighting, which uses within-task defender-reward variability to adjust each task's contribution to attacker and defender updates. Extensive experiments on agent safety and general capability benchmarks demonstrate that our method improves adversarial robustness while maintaining general agent capabilities.
