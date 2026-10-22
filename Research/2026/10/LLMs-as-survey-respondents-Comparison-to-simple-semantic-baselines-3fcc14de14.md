---
title: "LLMs as survey respondents: Comparison to simple semantic baselines"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29645"
tags: ["问卷模拟", "语义基线", "LLM"]
---

# LLMs as survey respondents: Comparison to simple semantic baselines

评估LLM用部分人类问卷数据预测新回答，发现其表现随已知比例下降并可能退化为嵌入相似基线。

[阅读原文](https://arxiv.org/abs/2610.29645)

## 内容

arXiv:2610.29645v1 Announce Type: new
Abstract: Large language models (LLMs) have been explored as surrogates for human survey respondents. A more promising application is data augmentation, where LLMs predict new responses from partial human data. However, the semantic similarity between questionnaire items is a known source of correlation between answers. It is thus unclear whether LLMs actually infer meaningful relationships between question-response pairs, or use surface-level comparison between questions as a heuristic. To assess this, we evaluated how three LLMs can predict responses to held-out items in two surveys measuring attitudes toward automated or light-electric vehicles, based on varying proportions of known responses. Performance was compared to two baselines, where new responses were derived by maximizing embedding-similarity to a prior response. While LLMs mostly predicted human responses better than baselines, their performance consistently declined with a lower share of known responses, even aligning with the baseline in one survey. Our results show that LLMs' capacities for augmenting replies varied across surveys, and can revert to the same levels as simpler embedding similarity baselines when less data is available.
