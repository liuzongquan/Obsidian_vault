---
title: "LLMs Can Design Near-Optimal OR Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.27296"
tags: ["gpt-5.6-sol", "运筹算法", "算法设计"]
---

# LLMs Can Design Near-Optimal OR Algorithms

测试显示gpt-5.6-sol仅凭一次提示即可在多数运筹基准上匹敌或超越专用算法。

[阅读原文](https://arxiv.org/abs/2608.27296)

## 内容

arXiv:2608.27296v4 Announce Type: replace
Abstract: We ask whether large language models (LLMs) can design effective algorithms for well-specified operations research (OR) problems. We study inventory control, queueing network control, and assortment optimization, using benchmark instances from recent papers in each area. We evaluate two levels of LLM use: at level 1, the model receives one problem instance and returns a solution for that instance; at level 2, it receives only the problem class description and broad parameter ranges, and returns an algorithm that maps instance parameters to solutions. Human input is minimal: we give one untuned prompt that describes the problem, and the model has access to a Python sandbox tool with a fixed compute budget.
The strongest model we test, gpt-5.6-sol, matches or outperforms the best method reported in those papers on almost all evaluated instances. This holds even at level 2, where the returned algorithm is fixed before seeing the evaluation instances. Performance also improves sharply across models released less than eight months apart, suggesting that this capability is moving quickly. Thus, for the well-specified operations problems we study, a single untuned LLM query can already produce algorithms competitive with specialized methods. These results suggest that frontier LLMs can be a serious empirical baseline for algorithm design in well-specified OR problems.
