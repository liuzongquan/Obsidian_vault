---
title: "AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38800"
tags: ["AAAWorld", "游戏生成", "人类评估"]
---

# AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

提出AAAWorld人类基准，含1001个生成游戏，用玩后评分衡量单提示生成AAA游戏的质量。

[阅读原文](https://arxiv.org/abs/2611.38800)

## 内容

arXiv:2611.38800v1 Announce Type: new
Abstract: As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed for spatial reasoning capability. However, evaluating generated games beyond runnability remains difficult: existing benchmarks rely mainly on programmatic checks or LLM-as-judges, overlooking the open-ended, subjective nature of player experience. We introduce AAAWorld, a human-grounded benchmark of 1,001 games across 15 primary and 42 secondary genres. Our play-before-judge protocol pairs synchronized gameplay recordings and inputs with human ratings to measure Reference Attainment (RA), the percentage of quality achieved relative to the reference game. We propose an Efficient Elimination Evaluation (EEE) mechanism to facilitate game generation evaluation across Easy, Medium, and Hard tasks, plus a 15-task challenge comparing five harnesses and four-round feedback strategies. In the main study, certified annotators contributed 11,794 qualified evaluations over 979 playable versions across eight models and five harnesses. GPT-6 Astra achieves the highest RA in all three OpenCode tiers and outperforms Opus 5.5 on Easy and Medium despite lower Auto checklist scores. Multi-round analysis shows player feedback outperforms Reward-driven Self-Improvement (RSI) guided by Auto reports across both playability bottlenecks and overall experience. Our trained Game Reviewer Agent (GRA) produces scores closer to human judgments than those of the frozen baselines, with DEV/TEST mean absolute errors of 6.92/7.45 when scoring shared human replays (GRA-35B) and 7.58/7.85 when playing and scoring its own trajectories (GRA-GRPO-9B).
