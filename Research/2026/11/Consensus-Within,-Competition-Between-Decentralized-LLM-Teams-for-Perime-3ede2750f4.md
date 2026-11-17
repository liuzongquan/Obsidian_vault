---
title: "Consensus Within, Competition Between: Decentralized LLM Teams for Perimeter Defense"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41044"
tags: ["LLM多智能体", "拍卖共识", "防御仿真"]
---

# Consensus Within, Competition Between: Decentralized LLM Teams for Perimeter Defense

在周界防御仿真中比较集中指挥与去中心化LLM团队，拍卖共识团队突破率15%最低。

[阅读原文](https://arxiv.org/abs/2610.41044)

## 内容

arXiv:2610.41044v2 Announce Type: replace
Abstract: The use of large language models (LLMs) to coordinate multi-agent teams raises a fundamental architectural question: whether task allocation should be centralized in a single LLM controller or distributed across autonomous LLM agents, particularly when communication is unreliable. In a deliberately simplified perimeter-defense simulation against LLM-controlled intruders, we compared a central commander, an auction-based consensus team and independent agents under five network conditions. Breach rates were 15% for the consensus team, 32% for the commander and 29% for independent agents. Burst message loss, falsified reports and limited radio range raised the commander's breach rate by 10 to 18 percentage points (pp), whereas the consensus team's changed by at most 5. In the consensus team, giving a low-cost LLM more authority over the bid computation raised its breach rate by 38 pp. With birds and civilian drones in airspace, we added an image for each to the input text state. Only the near-frontier model treated them apart from intruders. Intruders disguised as existing taxidermy bird drones were mistaken for birds by both low-cost and near-frontier LLMs, being dropped from pursuit in 59-61% of near-frontier decisions (1-16% before). However, a one-sentence forewarning in the prompt lowered it to 0-25%. We find that the LLM team with a dedicated external conflict-resolution protocol had the fewest breaches. The code is available at https://github.com/the-kas-lab/consensus-within-competition-between.
