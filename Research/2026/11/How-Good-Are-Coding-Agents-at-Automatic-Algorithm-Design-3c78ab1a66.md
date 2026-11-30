---
title: "How Good Are Coding Agents at Automatic Algorithm Design?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36339"
tags: ["编码Agent", "组合优化", "算法设计"]
---

# How Good Are Coding Agents at Automatic Algorithm Design?

论文在五个组合优化域评测四个编码Agent自动设计算法，能改进成熟求解器并泛化到未见实例，但从零构建复杂求解器仍远落后专家。

[阅读原文](https://arxiv.org/abs/2611.36339)

## 内容

arXiv:2611.36339v1 Announce Type: new
Abstract: High-performance solvers for combinatorial optimization problems typically rely on human expert design. Most existing approaches to automatic heuristic design with large language models (LLMs) use predefined evolutionary or tree-search workflows to guide heuristic generation and improvement. General-purpose coding agents can choose which parts of a solver to modify and adapt their development process based on execution feedback. We evaluate their performance in automatic algorithm design across five problem domains, from permutation flow-shop scheduling and the traveling salesman problem to the 2018, 2020, and 2022 ROADEF/EURO industrial challenges. We study both the improvement of existing solvers and the development of solvers from scratch. The four agent-model pairs are Codex (GPT-6-Astra), Kimi-code (KIMI-K3), Zcode (GLM-5.3), and DeepSeek Harness (DeepSeek-V4-Flash). Within a unified evaluation framework, we compare them with fixed-workflow baselines (ReEvo and OpenEvolve) and strong human references, evaluating solution quality, solving success rates, held-out generalization, and code modifications. Coding agents can match or outperform the evaluated fixed-workflow methods and further improve existing high-performance solvers, with gains transferring to unseen instances across multiple domains. Their performance depends on problem complexity and the development starting point. From scratch, coding agents can outperform human references on relatively simple problems but still fall far behind mature expert solvers on complex ones. On highly complex solvers, their improvements do not necessarily surpass simple parameter adjustments.
