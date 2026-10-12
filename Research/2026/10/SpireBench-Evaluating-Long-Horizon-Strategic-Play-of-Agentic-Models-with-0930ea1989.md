---
title: "SpireBench: Evaluating Long-Horizon Strategic Play of Agentic Models with Slay the Spire"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12596"
tags: ["SpireBench", "长程推理", "Slay the Spire"]
---

# SpireBench: Evaluating Long-Horizon Strategic Play of Agentic Models with Slay the Spire

发布SpireBench基准，让20个LLM在最高难度下玩完整杀戮尖塔，前沿模型超启发式基线但仍远逊专家，且长程中风险判断失误。

[阅读原文](https://arxiv.org/abs/2610.12596)

## 内容

arXiv:2610.12596v1 Announce Type: new
Abstract: Agentic large language models now tackle complex tasks, yet strategic reasoning over long horizons is under-studied: most agentic benchmarks are short and episodic, and performance on long tasks is hard to dissect into stored knowledge, reasoning and luck. We introduce SpireBench, in which models play the complete commercial deck-builder Slay the Spire (StS), where early decisions decide long-term success. Across 20 large language models (LLMs) at the game's highest difficulty, frontier models beat heuristic baselines and match the average human player but remain far behind experts. This gap widens as the run lengthens: the strongest models win the first act as often as experts, then fall behind. What separates strong models from weak is how well they play each fight; all of them misjudge risk over a run, preserving health rather than spending it to grow stronger. A comprehensive, self-consistent renaming of every game term shows that part of their performance rests on prior knowledge of the game, and models do not improve from the memories they write across runs, which are often wrong and overly cautious. Our harness is the first to give a model the complete original game, and we compare it with existing harnesses. Overall, SpireBench offers an unsaturated long-horizon benchmark with tools to locate where and why agents fail.
