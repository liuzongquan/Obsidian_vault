---
title: "Beyond Reasoning: RL-Policy Guided LLM Inference for Efficient Strategy in Liar's Poker"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.03724"
tags: ["Solly", "Liar's Poker", "自博弈RL"]
---

# Beyond Reasoning: RL-Policy Guided LLM Inference for Efficient Strategy in Liar's Poker

自博弈强化学习智能体Solly在多玩家Liar's Poker达精英人类水平并胜过大模型。

[阅读原文](https://arxiv.org/abs/2511.03724)

## 内容

arXiv:2511.03724v4 Announce Type: replace
Abstract: AI researchers have long focused on poker-like games as a testbed for environments characterized by multi-player dynamics, imperfect information, and reasoning under uncertainty. While recent breakthroughs have matched elite human play at no-limit Texas hold'em, the multi-player dynamics are subdued: most hands converge quickly with only two players engaged through multiple rounds of bidding. In this paper, we present Solly, the first AI agent to achieve elite human play in reduced-format Liar's Poker, a game characterized by extensive multi-player engagement. We trained Solly using self-play with a model-free, actor-critic, deep reinforcement learning algorithm. Solly played at an elite human level as measured by win rate (won over 50% of hands) and equity (money won) in heads-up and multi-player Liar's Poker. Solly also outperformed large language models (LLMs), including those with reasoning abilities, on the same metrics. Solly developed novel bidding strategies, randomized play effectively, and was not easily exploitable by world-class human players. In one extension, when Solly's policies were provided to LLMs as a domain-specific guide for inference, LLM performance improved and token costs decreased. This result suggests that low-cost RL agents can be used to boost LLM efficiency and reasoning capabilities.
