---
title: "Holistic Diversity Management in LLM-Guided Evolutionary Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38407"
tags: ["HoliDivEvolve", "岛模型", "进化搜索"]
---

# Holistic Diversity Management in LLM-Guided Evolutionary Search

提出全流程管理岛间多样性的LLM引导进化搜索方法，包含差异化初始化、轨迹自适应选择与增长自适应迁移。

[阅读原文](https://arxiv.org/abs/2610.38407)

## 内容

arXiv:2610.38407v2 Announce Type: replace
Abstract: LLM-guided evolutionary search iteratively selects existing programs, uses LLMs as mutation operators to generate a new program, and evaluates it to guide subsequent search. To preserve diversity and reduce the risk of premature convergence, it often adopts the island model, in which groups of programs, called islands, evolve separately. However, this structure alone does not guarantee distinct search directions, as islands may start from similar programs or converge toward similar solutions during evolution. This suggests that diversity must be considered throughout the search process, from initializing islands with distinct programs to developing island trajectories and sharing discoveries across islands. To this end, we propose HoliDivEvolve , a holistic approach to establishing and effectively utilizing island diversity throughout evolutionary search. Specifically, we introduce diverse initialization to establish different initial programs, trajectory adaptive island selection to allocate computation based on current score, recent growth, and the remaining search budget, and growth adaptive migration to share alternative ideas across islands. Experiments across diverse benchmarks show that HoliDivEvolve achieves competitive performance on most evaluated tasks. We further conduct controlled analyses to examine how our design choices affect search behavior and final performance.
