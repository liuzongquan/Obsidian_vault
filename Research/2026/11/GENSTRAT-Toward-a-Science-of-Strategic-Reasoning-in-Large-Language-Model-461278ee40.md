---
title: "GENSTRAT: Toward a Science of Strategic Reasoning in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.23238"
tags: ["GENSTRAT", "策略推理", "程序化基准"]
---

# GENSTRAT: Toward a Science of Strategic Reasoning in Large Language Models

GENSTRAT程序化生成二人零和不完全信息下注游戏，构建50游戏基准并举办12个模型、逾4万场比赛的锦标赛。

[阅读原文](https://arxiv.org/abs/2605.23238)

## 内容

arXiv:2605.23238v2 Announce Type: replace
Abstract: Fixed game suites for evaluating strategic reasoning in large language models (LLMs) saturate and are hard to keep free of contamination. We introduce GENSTRAT, a system for evaluating the strategic capabilities of LLMs driven by procedural generation of two-player zero-sum imperfect-information betting games, allowing an evaluator to draw novel, fresh games on demand. Each game is characterized on a scale of five complexity axes (state space, temporal contingency, opponent dependence, private information, precision) and measured by Monte Carlo simulation. Using this generator, we construct a 50-game benchmark and hold a tournament of twelve frontier and open-weight models, gathering data from over 40,000 LLM vs. LLM matches. We further construct a composite complexity axis, and find that, on the eight hardest games, the gap between the best and worst model is 1.7x its value across the whole set of games. Ablations show that a higher thinking budget, disclosing the opponent's strategy, and higher reasoning matched to a game's specific demands (for private information and planning depth) were associated with higher margins for the LLM player.
