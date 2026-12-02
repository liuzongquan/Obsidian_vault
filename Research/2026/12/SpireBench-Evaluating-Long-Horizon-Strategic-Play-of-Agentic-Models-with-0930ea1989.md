---
title: "SpireBench: Evaluating Long-Horizon Strategic Play of Agentic Models with Slay the Spire"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12596"
tags: ["SpireBench", "长程决策", "杀戮尖塔"]
---

# SpireBench: Evaluating Long-Horizon Strategic Play of Agentic Models with Slay the Spire

提出SpireBench，用完整《杀戮尖塔》游戏评测20个LLM的长程战略决策能力。

[阅读原文](https://arxiv.org/abs/2610.12596)

## 内容

arXiv:2610.12596v2 Announce Type: replace
Abstract: Agentic large language models now tackle complex tasks, yet strategic reasoning over long horizons is under-studied: most agentic benchmarks are short and episodic, and performance on long tasks is hard to dissect into stored knowledge, reasoning, and luck. We introduce SpireBench, in which models play the complete commercial roguelike deck-builder Slay the Spire, where players build their future action space by drafting cards into a deck over the course of the game. Across 20 large language models (LLMs) at the game's highest difficulty, frontier models beat heuristic baselines, matching the average human player but far behind experts. This gap widens as the run lengthens: the strongest models win the first act as often as experts, then fall behind. What separates strong models from weak ones is their short-term decision making; all misjudge risk over the medium-term, preserving hit points rather than pursuing larger rewards that would let them grow stronger. Our puzzle suite shows the same in isolation: accuracy falls as a decision's payoff is further into the future, even when outcomes are certain. A self-consistent renaming of every game term shows that part of their performance rests on prior knowledge of the game, and models do not reliably improve from the memories they write across runs, which are often wrong and overly cautious. Our harness is the first to give a model the complete original game. Overall, SpireBench offers an unsaturated long-horizon benchmark with tools to locate where and why agents fail.
