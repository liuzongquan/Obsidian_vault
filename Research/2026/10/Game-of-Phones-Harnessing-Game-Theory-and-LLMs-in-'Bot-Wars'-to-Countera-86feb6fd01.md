---
title: "Game of Phones: Harnessing Game Theory and LLMs in 'Bot Wars' to Counteract Phone Scams"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26781"
tags: ["反诈骗", "博弈论", "LLM智能体"]
---

# Game of Phones: Harnessing Game Theory and LLMs in 'Bot Wars' to Counteract Phone Scams

提出博弈论框架让LLM在对话中学习反诈骗策略，比非自适应基线更接近纳什均衡。

[阅读原文](https://arxiv.org/abs/2610.26781)

## 内容

arXiv:2610.26781v1 Announce Type: cross
Abstract: Phone scams impose substantial and growing costs on individuals and financial systems worldwide, yet existing countermeasures impose no resource cost on perpetrators. Strategic scam-baiting, in which automated agents engage scammers to deplete their operational capacity, offers a proactive alternative but requires dynamic strategy adaptation that static systems cannot provide. We introduce a game-theoretic framework enabling LLMs to learn effective counter-strategies through in-context experience without fine-tuning. The framework models scammer-baiter interactions as a two-player game with empirically grounded strategies and utility functions, using Nash equilibrium as a formal benchmark for evaluating learned behaviour. Across 300 simulated dialogues and three LLM architectures, adaptive strategy selection achieves 28.9-79.7% closer alignment to Nash equilibrium than non-adaptive baselines. The code and an annotated dataset of 300 dialogues with turn-level strategy labels and utility scores are released at https://github.com/nardinebasta/GameofPhones\_/ .
