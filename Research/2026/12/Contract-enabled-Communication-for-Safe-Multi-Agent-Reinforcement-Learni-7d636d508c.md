---
title: "Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00538"
tags: ["通信契约", "安全MARL", "Dec-POMDP"]
---

# Contract-enabled Communication for Safe Multi-Agent Reinforcement Learning

提出通信感知契约屏蔽，在通信预算下保障多智能体强化学习安全。

[阅读原文](https://arxiv.org/abs/2612.00538)

## 内容

arXiv:2612.00538v1 Announce Type: cross
Abstract: We study safe learning in cooperative decentralised partially observable Markov decision processes (Dec-POMDPs) with a shared infinite-horizon safety objective and a strict team communication budget. We introduce \emph{communication-aware contract shielding}, in which a decentralised two-phase shield first masks independently selected broadcasts, so every joint combination satisfies the budget constraint and preserves a safe continuation, then masks physical actions using an episode-selected assume-guarantee contract. Each agent's masks read only a finite summary of its local history, and we characterise when a finite shield preserves optimal safe return. To quantify communication, we compute worst-case token usage for a shield and policies whose choice supports depend on its finite memory, and the least such usage among safe deterministic policies using that memory. Our experiments cover 18 algorithmic variants on 7 communication-sensitive environments with up to 10 agents.
