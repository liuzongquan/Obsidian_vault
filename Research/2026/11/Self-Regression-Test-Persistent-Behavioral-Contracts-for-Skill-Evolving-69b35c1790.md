---
title: "Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36802"
tags: ["自进化智能体", "回归测试", "技能编辑"]
---

# Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents

提出自回归测试SRT，为每个技能维护版本化回归断言并据此提交、修复或回滚编辑，四类算子三个基准上保留准确率提升8.3-11.4点。

[阅读原文](https://arxiv.org/abs/2611.36802)

## 内容

arXiv:2611.36802v1 Announce Type: new
Abstract: Self-evolving agents rewrite reusable skills to adapt, but edits can silently break behaviors that other tasks depend on. Aggregate safeguards such as regularization and replay do not identify the behaviors at risk. Self-Regression-Test (SRT) gives each skill a versioned regression suite as a partial contract. A synthesizer turns past trajectories into outcome, trace, and negative predicates with severity labels. Predicates run on cached inputs, and semantic outcomes use a five-vote LLM judge checked in an independent audit. An executor checks each proposed edit against the suite, and a controller uses the verdicts to commit, attempt bounded repair, or roll back the edit. SRT refreshes the suite periodically and leaves policy weights and the upstream evolution operator untouched. Across four operators and three benchmarks, SRT improves retained accuracy by 8.3-11.4 points at a 0.8-1.5-point adaptation cost, with paired confidence intervals excluding zero in all twelve cells. Default overhead is about 14%. A six-cell matched-budget comparison separates this gain from rejection alone and extra computation. In a 2-by-2 study, persistent tests lower erosion by 1.6 points compared with regenerating tests at the same verifier budget and with the same repair loop. A 600-update independent audit reaches F1 0.90, and 150 naturally proposed updates yield F1 0.85. Hidden paraphrases pass at 90.3% versus 71.0% for snapshot exact match. The contract certifies behavior only on inputs its predicates deterministically cover. LLM judge errors are measured empirically, and per-skill contracts do not compose across simultaneous multi-skill refactorings.
