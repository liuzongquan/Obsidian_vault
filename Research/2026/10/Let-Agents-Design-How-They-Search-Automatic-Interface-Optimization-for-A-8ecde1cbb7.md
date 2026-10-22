---
title: "Let Agents Design How They Search: Automatic Interface Optimization for Agentic Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29250"
tags: ["SearchWeaver", "智能体搜索", "接口优化"]
---

# Let Agents Design How They Search: Automatic Interface Optimization for Agentic Search

提出SearchWeaver自动优化智能体搜索接口，联合调整语料工件、工具和指令，提升BrowseComp-Plus准确率。

[阅读原文](https://arxiv.org/abs/2610.29250)

## 内容

arXiv:2610.29250v1 Announce Type: new
Abstract: Agentic search depends on the interface through which a language-model agent accesses and explores a corpus. Existing interface designs are fixed by hand and applied unchanged to every corpus, although effective designs may depend on the corpus. We introduce SearchWeaver, a framework for automatic search interface optimization guided by downstream search performance. A proposer uses execution trajectories and task rewards to jointly revise corpus artifacts, executable tools, and usage instructions. This pro cess optimizes what information is prepared in advance, which operations tools perform, and which decisions remain with the search agent. With GPT-5.4-nano, the optimized interfaces improve answer accuracy from 71.6% to 78.4% on BrowseComp-Plus and average nDCG@10 from 45.7 to 55.0 across four BRIGHT subsets over Direct Corpus Interaction. These findings highlight the value of jointly optimizing corpus artifacts, executable tools, and usage instructions to develop effective search interfaces.
