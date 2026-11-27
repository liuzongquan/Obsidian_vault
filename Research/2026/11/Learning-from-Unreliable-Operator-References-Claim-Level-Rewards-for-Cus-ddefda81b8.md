---
title: "Learning from Unreliable Operator References: Claim-Level Rewards for Customer Support Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34341"
tags: ["GRPO", "客服智能体", "幻觉率"]
---

# Learning from Unreliable Operator References: Claim-Level Rewards for Customer Support Agents

用声明级GRPO奖励验证客服回复，离线幻觉率8.6%，A/B无人工关闭率升至80.8%。

[阅读原文](https://arxiv.org/abs/2611.34341)

## 内容

arXiv:2611.34341v1 Announce Type: new
Abstract: Even a correct operator reply can be an unreliable training target for a customer-support agent. About a quarter of the factual claims in these replies lacked full support in the agent's knowledge base and tool records. We treat operator replies as claims to verify rather than answers to imitate. Unverified claims guide revisions to the knowledge base and tools. Verified claims serve as coverage targets in a claim-level GRPO reward that scores factual precision against the evidence the agent retrieved for its answer. On an offline benchmark, 8.6% of the GRPO agent's text answers were flagged for hallucinations, compared with 13.6% for the supervised fine-tuning baseline. In a randomized A/B test against the existing procedural bot, the deployed system increased the share of conversations closed without a human operator from 63.3% to 80.8%.
