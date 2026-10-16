---
title: "LLMs Can Design Near-Optimal OR Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.27296"
tags: ["运筹优化", "算法设计", "gpt-5.6-sol"]
---

# LLMs Can Design Near-Optimal OR Algorithms

研究LLM设计运筹优化算法，gpt-5.6-sol在库存控制、排队网络与选品任务上几乎全部实例匹配或超越论文最优方法。

[阅读原文](https://arxiv.org/abs/2608.27296)

## 内容

arXiv:2608.27296v3 Announce Type: replace
Abstract: We ask whether large language models (LLMs) can design effective algorithms for well-specified operations research (OR) problems. We study inventory control, queueing network control, and assortment optimization, using benchmark instances from recent papers in each area. We evaluate two levels of LLM use: at level 1, the model receives one problem instance and returns a solution for that instance; at level 2, it receives only the problem class description and broad parameter ranges, and returns an algorithm that maps instance parameters to solutions. Human input is minimal: we give one untuned prompt that describes the problem, and the model has access to a Python sandbox tool with a fixed compute budget.
The strongest model we test, gpt-5.6-sol, matches or outperforms the best method reported in those papers on almost all evaluated instances. This holds even at level 2, where the returned algorithm is fixed before seeing the evaluation instances. Performance also improves sharply across models released less than eight months apart, suggesting that this capability is moving quickly. Thus, for the well-specified operations problems we study, a single untuned LLM query can already produce algorithms competitive with specialized methods. These results suggest that frontier LLMs can be a serious empirical baseline for algorithm design in well-specified OR problems.
