---
title: "Does Centralized Learning Help Embodied Agents Coordinate, and When Can a Tabular Study Tell?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.17454"
tags: ["集中式Q学习", "多智能体", "表格实验"]
---

# Does Centralized Learning Help Embodied Agents Coordinate, and When Can a Tabular Study Tell?

在捕食者-猎物表格环境中对比独立与集中式Q学习，发现集中式在多数组格上反而损害协调。

[阅读原文](https://arxiv.org/abs/2601.17454)

## 内容

arXiv:2601.17454v3 Announce Type: replace-cross
Abstract: Tabular studies are a common way to compare independent and centralized multi-agent learners, because they avoid function approximation. A natural expectation is that centralized learning, which learns joint actions, helps agents coordinate, especially when their bodies make solo success hard. Earlier work tests this only in parts: it measures coordination for one learning method, compares methods with the agents' bodies fixed, or varies speed but reports only how well the team did. We test it in a predator-prey environment, where teammates cooperatively hunt together while two teams compete. We compare independent Q-learning (IQL) with central Q-learning (CQL) in all four predator and prey pairings, under limits on speed and stamina, on a 5x5 and an 8x8 grid trained for 200,000 episodes each, and check that the agents learn on both. We measure coordination directly, with predictions for the main measurement fixed in advance. In this task, where one predator can capture prey alone, we find three things. First, CQL costs its agents in both roles on both grids, and its predators coordinate no more than IQL's. Second, its one benefit comes from acting on the best joint action: this cut capture time by 42% on the small grid with faster prey and unlimited stamina, but helped nowhere on the larger grid, where the best joint action had mostly never been tried. Third, on the larger grid a tie-breaking default decided which method won, even though the agents had passed a learning check. A tabular comparison can therefore be trusted only if it also checks how much of the state space the agents covered and implements the methods alike. We propose simple checks for both.
