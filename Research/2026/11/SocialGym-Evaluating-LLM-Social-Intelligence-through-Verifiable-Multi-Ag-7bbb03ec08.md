---
title: "SocialGym: Evaluating LLM Social Intelligence through Verifiable Multi-Agent Games"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.09128"
tags: ["SocialGym", "多智能体游戏", "社交智能"]
---

# SocialGym: Evaluating LLM Social Intelligence through Verifiable Multi-Agent Games

发布22个多智能体社交游戏基准，用Elo评估10个LLM，揭示角色与游戏族排名差异。

[阅读原文](https://arxiv.org/abs/2608.09128)

## 内容

arXiv:2608.09128v2 Announce Type: replace-cross
Abstract: Large Language Model (LLM) agents are increasingly deployed in multi-agent social settings where they must cooperate, negotiate, and adapt to other agents. Measuring these social skills is hard because most social interactions offer no objective ground truth. Evaluations often fall back on LLM judges, which are costly, subjective, and noisy. We introduce SocialGym, an environment of 22 multi-agent social games, from matrix games to hidden-role deduction, with verifiable outcomes determined by game rules. We benchmark ten LLMs across all games and roles using an Elo tournament. Our results show that no model is best in every game, and rankings shift across game families and sides. Secret keeping correlates more strongly with theory-of-mind and privacy benchmarks than with general knowledge benchmarks. Half of the models give away their side's secret in Chameleon and Spyfall, and the smallest models are not reliably better than chance at voting for hidden opponents in most hidden-role games. Finally, we examine whether models can improve their play by reflecting on self-play and writing strategy playbooks, finding mixed results across models and games. SocialGym provides verifiable measures for diagnosing LLM social capabilities across settings and roles.
