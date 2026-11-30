---
title: "DSArena: Evaluating LLMs as Data Science Agents through Human Preferences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36888"
tags: ["DSArena", "人类偏好", "Claude Opus 5"]
---

# DSArena: Evaluating LLMs as Data Science Agents through Human Preferences

推出基于人类偏好的数据科学智能体评测平台DSArena，2038票显示Claude Opus 5领先、GPT-5.6 Sol与DeepSeek V4.1 Flash随后。

[阅读原文](https://arxiv.org/abs/2611.36888)

## 内容

arXiv:2611.36888v1 Announce Type: new
Abstract: Large language model (LLM)-based data science agents show strong potential for automating end-to-end analytical workflows, yet evaluating their performance remains challenging because real-world problems are open-ended and rarely have a single correct solution. Existing benchmarks rely largely on rule-based checks or LLM judges, capturing only a partial view of what users value. We introduce DSArena, an online platform for evaluating LLMs as data science agents through human preferences. Users submit their own tasks and datasets and compare two complete analyses in randomized A/B positions, with model identities hidden until voting. Applying Bradley--Terry estimation to 2,038 votes from 779 users across 12 LLMs, we find that Claude Opus 5 leads the leaderboard, followed by GPT-5.6 Sol and DeepSeek V4.1 Flash. Analyzing both subjective voting reasons and objective execution and report features shows that users most often cite completeness, while longer runtimes and more figures and tables consistently increase the odds of preference. Comparing human votes with three LLM judges on 500 sampled pairs reveals clear differences: humans select reports with more figures and pages 13.0% and 11.3% more often than the judge mean, respectively, whereas LLM judges more often favor more tool calls and generated files and emphasize validation, numerical consistency, and statistical support. These findings clarify human-AI evaluation gaps and provide preference data for reward modeling and agent training.
