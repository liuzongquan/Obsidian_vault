---
title: "AutoAlphaBench: Can an Agent Find Alpha that Survives the Future?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37610"
tags: ["AutoAlphaBench", "量化选因子", "Agent评测"]
---

# AutoAlphaBench: Can an Agent Find Alpha that Survives the Future?

提出AutoAlphaBench比较四种Agent量化研究设定，发现自由选题下模型排名显著变化。

[阅读原文](https://arxiv.org/abs/2611.37610)

## 内容

arXiv:2611.37610v2 Announce Type: replace
Abstract: Quantitative investment research seeks signals that hold up on new marketdata and add distinct sources of return to a portfolio. Language-model agents can implement and backtest a human given hypotheses, yet existing evaluations offer limited evidence on whether they can successfully choose what deserves investigating. We thus introduce AutoAlphaBench to compare four research settings under a common evaluation protocol. Agents investigate a provided hypothesis to test execution capability, select ahypothesis within an assigned research direction in Guided, and choose what to investigate independently in Free or with access to earlier proposals in Cascaded. We assess out-of?sample factor quality, factor diversity and portfolio performance. Experiments show thatmodel rankings shifted under independent hypothesis selection, with Opus 5.5 falling fromfirst in Provided Hypothesis to last in Free. Compared with Guided, Cascaded produced greater factor diversity and lower mean factor quality. Its portfolios had smaller maximum drawdowns in most matched comparisons, with lower annualized excess returns on average.These findings motivate research on how autonomous agents can build on prior proposals to discover more complementary signals while sustaining out-of-sample quality.
