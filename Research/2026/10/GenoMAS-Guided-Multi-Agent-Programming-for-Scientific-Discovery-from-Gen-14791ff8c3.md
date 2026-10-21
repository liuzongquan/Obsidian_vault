---
title: "GenoMAS: Guided Multi-Agent Programming for Scientific Discovery from Genomic Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2507.21035"
tags: ["GenoMAS", "多智能体", "基因组分析"]
---

# GenoMAS: Guided Multi-Agent Programming for Scientific Discovery from Genomic Data

提出多智能体框架GenoMAS，通过类型化消息传递与引导式规划分解任务，在GenoTEX上去预处理CSC达89.13%、性状相关基因F1为60.48%，分别超过先前工作10.61%和16.85%。

[阅读原文](https://arxiv.org/abs/2507.21035)

## 内容

arXiv:2507.21035v4 Announce Type: replace
Abstract: Gene expression analysis holds the key to many biomedical discoveries, yet extracting insights from raw transcriptomic data remains challenging due to the complexity of multiple large, semi-structured files and the need for extensive domain expertise. Current approaches either rely on inflexible workflows that fail in edge cases or fully autonomous agents that lack the precision required for rigorous scientific inquiry. GenoMAS addresses this by presenting a team of LLM-based agents that integrates structured workflows with autonomous adaptability, orchestrating diverse specialized agents through typed message-passing protocols. At its core lies a guided-planning framework where programming agents decompose task guidelines into Action Units and dynamically choose to advance, revise, bypass, or backtrack, maintaining logical coherence while adapting to the idiosyncrasies of genomic data. On the GenoTEX benchmark, GenoMAS achieves 89.13% CSC for data preprocessing and 60.48% $F\_1$ for identifying trait-associated genes, surpassing prior art by 10.61% and 16.85%. Beyond transcriptomics, it outperforms strong agent baselines on ScienceAgentBench and DiscoveryBench, two independent bioinformatics benchmarks. Qualitative analysis shows that GenoMAS identifies gene-phenotype associations that are biologically plausible and corroborated by the literature.
