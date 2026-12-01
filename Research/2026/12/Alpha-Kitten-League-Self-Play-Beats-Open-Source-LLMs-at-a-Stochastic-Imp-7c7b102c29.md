---
title: "Alpha-Kitten: League Self-Play Beats Open-Source LLMs at a Stochastic Imperfect-Information Card Game"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40291"
tags: ["Alpha-Kitten", "联赛自博弈", "Exploding Kittens"]
---

# Alpha-Kitten: League Self-Play Beats Open-Source LLMs at a Stochastic Imperfect-Information Card Game

用联赛自博弈训练Exploding Kittens智能体，以8.5:1击败Qwen3-30B-A3B。

[阅读原文](https://arxiv.org/abs/2611.40291)

## 内容

arXiv:2611.40291v1 Announce Type: new
Abstract: We train league self-play agents for Exploding Kittens, a two-player card game with hidden information, 186 discrete actions and a $\pm1$ reward only at the end of each game. Ten training runs cover five recipes, and we evaluate the agents over 1.33 million games. Two open-weight LLMs that see exactly what the agents see lose 8.5:1 (Qwen3-30B-A3B) and 6.5:1 (Gemma-4-31B). We then study three parts of the recipe. Keeping fixed outside opponents in training makes a recipe the hardest to beat for every outside opponent we tested, but its agents average 17.7th of 20 in a playoff against the other trained agents. Distilling five different algorithms and a rule-based bot into a six-expert mixture gives a student weaker than its best teacher, and after self-play, agents distilled from six checkpoints of one algorithm beat those distilled from the varied teachers. The mixture-of-experts gate picks different experts in different game phases, but using one expert instead of two changes only 1.3-2.7% of moves. Finally, the best agent depends on how wins are counted: in a 50-agent round robin, one agent is first by games won but eighth by opponents beaten, and in 15% of the trios drawn from the top 20, the three agents beat each other in a circle.
