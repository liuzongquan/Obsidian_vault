---
title: "RAW: Refusal Aversion in the Wild, A Causal Measurement Method for Deployed LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21641"
tags: ["拒绝率", "用户留存", "因果测量"]
---

# RAW: Refusal Aversion in the Wild, A Causal Measurement Method for Deployed LLMs

用LLM随机性做自然实验，测得一次拒答使后续再参与下降3到17个百分点，每条千次对话成本约0.3美元。

[阅读原文](https://arxiv.org/abs/2611.21641)

## 内容

arXiv:2611.21641v1 Announce Type: cross
Abstract: Deployed LLMs field hundreds of millions of conversations a day and refuse a non-trivial fraction of user requests, yet the user-side cost of refusal, whether users disengage and by how much, is unmeasured on any production model: a blind spot for the consumer-facing platforms built on them. A/B-testing refusal is ethically and operationally constrained on frontier-lab products and unavailable to third-party platforms deploying these models through a fixed API. We introduce RAW, a method that uses LLM stochasticity as a natural experiment: at near-identical prompts in any existing log, the same model sometimes refuses and sometimes does not, and that variation identifies the causal user-side effect of refusal. Applying the method to 15 deployed LLMs in LMSYS-Chat-1M and WildChat, with user-clustered inference, we find that for about half of the models we can measure precisely, a refusal costs 3 to 17 pp of subsequent re-engagement; the rest show no distinguishable effect, among them one deployment whose positive point estimate we trace to persistent users retrying the refused request. Our contribution is the measurement method, which runs on any deployed model from logs alone for about \$0.30 per 1,000 conversations. We release labels, moderation scores, prompt embeddings, and pipeline code.
