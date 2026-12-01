---
title: "NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38050"
tags: ["NL2Repo-Pro", "编码智能体", "特征接受率"]
---

# NL2Repo-Pro: Benchmarking Multilingual Production-Scale Library Development Feature by Feature

构建150个生产级库生成任务，Claude Opus 5.5测试通过率87.2%但特征接受率仅61.7%，仅7个库全特征通过。

[阅读原文](https://arxiv.org/abs/2611.38050)

## 内容

arXiv:2611.38050v1 Announce Type: cross
Abstract: Coding agents have progressed from writing single functions to resolving issues in real repositories and, most recently, to building entire repositories from natural-language requirements. As these repositories grow to the size of a production library, benchmarks face two challenges: specifying requirements that depend on one another, and measuring how much of a delivery works, which a whole-task verdict misses and a test pass rate can overstate. We present NL2Repo-Pro, a benchmark of 150 tasks built from real libraries with a median of 74 thousand lines of code, spanning five programming languages and 14 project types. Each task specifies a library through an overview document, which arranges its features in dependency layers, and a specification for each feature. From these documents, the agent builds the library from scratch, without network access and without seeing the original repository's tests. These tests then grade the delivery feature by feature: a feature is accepted when every test that directly calls its code passes, and the main score, the Feature Acceptance Rate (FAR), is the share of features accepted. Of the four frontier systems we evaluate, Claude Opus 5.5 is the strongest. It passes 87.2% of the tests but has a FAR of 61.7%, and only 7 of its 150 libraries have every feature accepted. The other three systems reach a FAR of 22.5% to 47.1%. The ranking does not rest on recall: it holds on the 44 repositories created in 2026, where no system writes even 1% of the hidden test names. FAR also separates systems with nearly equal test pass rates: on the 32 tasks where Claude Opus 5.5 and GPT-6.1 Sol both pass at least 95% of the tests, their test pass rates differ by 1.7 points and their FAR by 16.2. Even the strongest system builds most of a production library but rarely a complete one, and getting every feature fully right remains an open challenge for coding agents.
