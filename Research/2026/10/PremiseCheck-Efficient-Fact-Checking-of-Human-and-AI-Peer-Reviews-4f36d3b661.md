---
title: "PremiseCheck: Efficient Fact-Checking of Human and AI Peer Reviews"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21046"
tags: ["PremiseCheck", "同行评审", "事实核查"]
---

# PremiseCheck: Efficient Fact-Checking of Human and AI Peer Reviews

提出PremiseCheck框架，先由LLM将评审意见拆成显式前提再由判定模型核查，成本约为前沿模型一半。

[阅读原文](https://arxiv.org/abs/2610.21046)

## 内容

arXiv:2610.21046v1 Announce Type: cross
Abstract: Peer review is under strain from the growth of submissions, and review comments written by humans or AI can misstate what a paper says. We introduce ReviewFact, a benchmark that labels such factual errors in review comments under one definition across NLP, machine learning, and the natural sciences, and that measures cost and latency alongside accuracy. A frontier LLM checks comments well but must read the whole paper for each check, while cheap decision models, which score whether a statement holds in a text, fall far short on whole comments that mix several implicit assertions. PremiseCheck is a framework that combines the two. An LLM rewrites each comment as explicit premises without reading the paper, and a decision model checks each premise against the paper. When each comment is checked on its own, PremiseCheck reaches accuracy comparable to GPT-5.5 across all three fields at about half its cost, and on NLP reviews at a quarter of its cost and less than half its latency.
