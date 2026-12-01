---
title: "Drafting for the Players: Player-Aware Values and Proposals for MOBA Draft Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38325"
tags: ["MOBA选人", "玩家感知", "值函数"]
---

# Drafting for the Players: Player-Aware Values and Proposals for MOBA Draft Search

在风暴英雄选人模型中引入十名玩家信息，使预测准确率从57.2%升至62.7%。

[阅读原文](https://arxiv.org/abs/2611.38325)

## 内容

arXiv:2611.38325v1 Announce Type: new
Abstract: A draft model for a multiplayer online battle arena game is a learned value function that scores a draft by its chance of winning, and a search drafter picks heroes by optimizing it. On 84,658 ranked Heroes of the Storm games from a later, untouched patch, adding the ten players raises accuracy from 57.2% to 62.7%. We score drafters by the players' later real results on the heroes each drafter gives them. Search over a hero-only value shows no detected gain over one-step greedy drafting, and adding the players to the value alone loses 3.3 points to player-aware greedy, because the candidate heroes still come from population behavior. When both the value and the candidates know the players, our drafter beats player-aware greedy by 2.2 points and the players' own drafts by 2.8 on those later results. The gain lies in the learned player-aware prior: picking straight from it, with no search at play time, is not detectably behind the full drafter, while a flat prior over greedy's candidates loses 3.6 points. The drafter stays on well-covered compositions, with 1.3% of its teams below a support floor against 6.3% of human teams.
