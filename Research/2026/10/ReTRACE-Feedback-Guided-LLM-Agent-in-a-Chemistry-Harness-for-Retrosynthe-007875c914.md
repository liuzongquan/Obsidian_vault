---
title: "ReTRACE: Feedback-Guided LLM Agent in a Chemistry Harness for Retrosynthesis Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24744"
tags: ["ReTRACE", "逆合成规划", "化学Agent"]
---

# ReTRACE: Feedback-Guided LLM Agent in a Chemistry Harness for Retrosynthesis Planning

提出ReTRACE化学工具编排Agent，在三个基准上87.4%/95.0%/86.7%目标进入前十路线通过审计。

[阅读原文](https://arxiv.org/abs/2610.24744)

## 内容

arXiv:2610.24744v1 Announce Type: new
Abstract: Computer-aided retrosynthesis has advanced through single-step prediction, tree search and route scoring, but complex targets still require judgement over the whole route, where stereochemistry, functional-group compatibility, cost and greenness interact. Here we present \textbf{\mbox{ReTRACE}} (\textbf{RE}trosynthesis with \textbf{T}ool-orchestrated \textbf{R}easoning \textbf{A}nd \textbf{C}ontext-aware \textbf{E}vidence), an agent that places a large language model (LLM) in a chemistry harness that integrates molecular tools, complementary single-step prediction engines, a purchasable starting-material library, a route memory and a multi-criterion route evaluator. Routes are judged by a new metric that combines programmatic checks with adversarial LLM review, and its verdicts are compared with a synthetic chemist's. The agent learns continually from evaluator feedback during search, diagnosing weak routes and backtracking to revise them. With Claude Opus 4.8, at least one of the top 10 routes proposed by ReTRACE passed the audit for 87.4\%, 95.0\% and 86.7\% of targets on the three benchmarks. Two prospective wet-lab syntheses show that ReTRACE route proposals can be converted into executable procedures after expert revision.
