---
title: "Automating the Detection of Requirement Dependencies Using Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.22456"
tags: ["LEREDD", "需求依赖", "RAG"]
---

# Automating the Detection of Requirement Dependencies Using Large Language Models

提出LEREDD，用RAG与上下文学习自动识别需求依赖，非依赖对F1达93%。

[阅读原文](https://arxiv.org/abs/2602.22456)

## 内容

arXiv:2602.22456v3 Announce Type: replace-cross
Abstract: Requirements are interconnected through various types of dependencies. Identifying these dependencies is essential, as they underpin critical decisions and influence a range of activities throughout the software development life cycle. However, this task is challenging, particularly in modern software systems, given the high volume of complex, coupled requirements, the ambiguity of Natural Language (NL), and constant change. Consequently, requirement dependency detection is often overlooked or performed manually. Large Language Models (LLMs) show strong NL processing capabilities, yet their effectiveness at identifying requirement dependencies remains underexplored. In this paper, we introduce LEREDD, an LLM-based approach for automated requirement dependency detection that leverages Retrieval-Augmented Generation (RAG) and In-Context Learning (ICL). It identifies diverse dependency types from NL requirements. We evaluate LEREDD across four datasets, including one from industry, comprising 929 requirement pairs. We compare LEREDD against two SOTA baselines, considering both intra-system and inter-system few-shot example selection. The results indicate that LEREDD outperforms the baselines, particularly in detecting specific dependency types. Furthermore, it achieves highly accurate classification for non-dependent requirements, with an average F1 score of 93% across all experiments. This is particularly significant because non-dependent pairs constitute the vast majority in real-world specifications. By reliably filtering these cases, LEREDD substantially reduces the manual effort and time of dependency analysis. Industrial experts exhibited a high level of agreement with LEREDD's predictions on an industrial dataset, further supporting its reliability and applicability in practice. Finally, we contribute an annotated dataset of requirement dependencies to support future research.
