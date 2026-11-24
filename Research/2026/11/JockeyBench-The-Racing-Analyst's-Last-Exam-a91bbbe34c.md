---
title: "JockeyBench: The Racing Analyst's Last Exam"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.19589"
tags: ["JockeyBench", "赛马预测", "Agent评测"]
---

# JockeyBench: The Racing Analyst's Last Exam

构建基于12年日本赛马记录的防泄漏回放基准JockeyBench，29个模型在考虑成本后平均回报均为负。

[阅读原文](https://arxiv.org/abs/2610.19589)

## 内容

arXiv:2610.19589v2 Announce Type: replace
Abstract: Evaluating LLM agents in noisy sequential forecasting is challenging: strong performance may reflect a capable initial predictor rather than successful online revision, while accurate forecasts may still fail to deliver economic value after costs and market frictions. Existing benchmarks rarely isolate revision gains, compare reusable model-written predictors with direct LLM forecasting on the same tasks, or assess forecast quality alongside research costs and realized returns. To address these gaps, we introduce JockeyBench, a leakage-controlled replay benchmark built from 12 years of Japanese horse-racing records. Agents acquire evidence at a cost and seal probabilistic forecasts before outcomes are revealed. To isolate the effect of revision, we pair each adaptive code-as-policy agent with a frozen copy of its initial predictor. We also compare code-as-policy, which executes reusable prediction programs, with LLM-as-policy, which forecasts each race directly. We evaluate 29 models on 324 races. The strongest initial predictors outperform a conditional-logit baseline trained on 20,730 races. The two top-ranked models retain their initial predictors throughout evaluation. Revision helps weaker predictors correct overconfidence, but updates driven by noisy outcomes can hurt performance. Code-as-policy generally produces more accurate forecasts at lower research cost, while models that struggle to write reliable predictors benefit from forecasting directly with LLM-as-policy. Yet all 29 models, including Claude Opus 5.5 and GPT-6 Astra, have negative mean returns in retrospective settlement. JockeyBench thus offers a demanding testbed for current LLM agents.
