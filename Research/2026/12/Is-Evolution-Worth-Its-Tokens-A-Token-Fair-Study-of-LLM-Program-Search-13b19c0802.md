---
title: "Is Evolution Worth Its Tokens? A Token-Fair Study of LLM Program Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40326"
tags: ["FlashEvolve", "程序搜索", "token公平对比"]
---

# Is Evolution Worth Its Tokens? A Token-Fair Study of LLM Program Search

在统一token账本下比较进化、best-of-N与精修三类LLM程序搜索，短精修策略在ALE-Bench上大幅领先。

[阅读原文](https://arxiv.org/abs/2611.40326)

## 内容

arXiv:2611.40326v1 Announce Type: new
Abstract: Large language models (LLMs) now search for programs that solve optimization problems by writing them, testing them on public cases and revising them. Searches spend one token budget in different ways. Archive-based evolution carries archived programs in every prompt, best-of-N never revises a program, and refinement revises one program at a time on its public feedback. We compare these allocations under one token ledger per problem that charges every call and prices each tested program in tokens. Our probe is FlashEvolve, which spends the budget on short refinement attempts that build on the best program, stop on a stall and restart, by rules that need no model call. In a pre-registered batch on 40 ALE-Bench problems with Claude Sonnet 4.6, the official five public cases and the benchmark's own scoring rules, FlashEvolve scores 140 points above our port of ShinkaEvolve and 116 above best-of-N at 600k tokens. Refinement from the statement alone scores 158 and 133 points above them, and starting attempts from the best program adds no separated gain. Both refinement searches score about 200 points above OpenEvolve. Pooled over ALE-Bench, CO-Bench and ten contests held after the model's knowledge cutoff, the leads over the port and best-of-N are 0.75 and 0.65 within-problem standard deviations. The archive raises the token price of each program, and the port also gains less from each program it tests. Our code is available at https://github.com/WujiangXu/flashevolve.
