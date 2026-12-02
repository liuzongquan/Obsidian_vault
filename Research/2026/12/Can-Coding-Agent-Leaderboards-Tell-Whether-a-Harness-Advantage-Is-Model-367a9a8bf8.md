---
title: "Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00693"
tags: ["Terminal-Bench", "SWE-bench", "榜单审计"]
---

# Can Coding-Agent Leaderboards Tell Whether a Harness Advantage Is Model-Specific? An Audit of Terminal-Bench and SWE-bench

审计Terminal-Bench与SWE-bench公开榜单，指现有记录无法判定harness增益是否为模型特定。

[阅读原文](https://arxiv.org/abs/2612.00693)

## 内容

arXiv:2612.00693v1 Announce Type: new
Abstract: Does a coding-agent harness help one model more than another? The answer is a difference of differences: two models, each run under two harnesses, with comparable runs in all four cells. We audit two public leaderboards and find that their public records cannot certify this comparison for any top-20 entry. On Terminal-Bench 2.0, 9 of the 17 single-model entries in the top 20 lie in a complete square, against 8 of 13 on SWE-bench Verified. None of these entries has a square whose four submissions fall within 30 days and record matching harness versions, and every per-task contrast we could inspect mixes protocols. The gaps sit in the newest entries: none of the six recent single-model Terminal-Bench top-20 entries has a square, against 9 of 11 older ones. Reusing submitted scores, five more model-harness runs on Terminal-Bench (six under stricter vendor constraints) and three on SWE-bench Verified give every single-model top-20 entry a square. A clean comparison under one protocol needs at least 28 and 20 runs. We give both designs and show how to report the task-paired uncertainty of the resulting comparisons.
