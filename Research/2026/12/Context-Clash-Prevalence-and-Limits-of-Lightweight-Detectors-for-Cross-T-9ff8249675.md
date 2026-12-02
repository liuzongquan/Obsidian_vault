---
title: "Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00485"
tags: ["Context Clash", "编码Agent", "指令冲突"]
---

# Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts

研究编码Agent跨工具指令冲突，约五分之一仓库存在不兼容配置。

[阅读原文](https://arxiv.org/abs/2612.00485)

## 内容

arXiv:2612.00485v1 Announce Type: cross
Abstract: Repository-level instructions act as persistent configuration for coding agents, yet projects increasingly maintain parallel files for different tools. These files can appear reasonable in isolation while prescribing incompatible actions. We estimate how often such cross-tool conflicts occur and test whether lightweight screeners can distinguish them from legitimate tool-specific guidance. Two annotators independently reviewed every eligible file pair in a probability sample of 128 repositories, followed by evidence-based adjudication. Conflicts affect roughly one in five eligible repositories and most often concern commands or toolchains. Under either annotator's independent labels, the lower confidence bound stays above one in ten. We evaluate lexical similarity, natural language inference (NLI), and a structured-atom model on a repository-disjoint held-out benchmark. At thresholds chosen to target high precision, each recovers at most one held-out conflict. In an exploratory post hoc analysis, the 37 pairs that NLI ranks highest contain 13 of the 23 held-out conflicts, which suggests NLI could help prioritize human review. These results establish cross-tool inconsistency as a measurable maintenance problem and provide a benchmark that separates conflicts from legitimate tool-specific differences.
