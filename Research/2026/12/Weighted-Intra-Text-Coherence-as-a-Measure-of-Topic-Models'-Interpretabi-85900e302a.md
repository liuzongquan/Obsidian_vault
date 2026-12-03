---
title: "Weighted Intra-Text Coherence as a Measure of Topic Models' Interpretability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01863"
tags: ["主题模型", "连贯性度量", "可解释性"]
---

# Weighted Intra-Text Coherence as a Measure of Topic Models' Interpretability

论文提出后验加权的文本内连贯性指标，在七个语料上评估主题模型可解释性并与主题链标注对比。

[阅读原文](https://arxiv.org/abs/2612.01863)

## 内容

arXiv:2612.01863v2 Announce Type: replace
Abstract: We ask which coherence measures identify models and topics that distinguish the subjects in a document. To measure intra-text coherence, we propose averaging association scores for nearby words in training texts, weighting each pair occurrence by the topic's posterior probabilities at both positions. We compared 24 models in each of seven corpora, including our RWGT-2026 collection of Russian Wikipedia articles labeled by subject. We averaged topic-level coherence over each model's 20 domain-specific topics. A large language model annotated 1,300 held-out documents. Word occurrences with the same subject label in a document formed a thematic chain. Eligible chains had at least two occurrences, sufficient vocabulary coverage, and defined topic probabilities. A topic led a chain if it alone had the highest mean posterior probability over the chain's in-vocabulary positions. Keeping that topic fixed, we took its mean in the chain it led and subtracted its highest mean in any other eligible chain of the document. For model consistency with the chain annotations, we averaged all defined differences. For a topic, we averaged those from chains it led. Across corpora, posterior-weighted normalized pointwise mutual information (NPMI) had the highest mean Spearman correlation with model consistency (+0.335). The mean was -0.254 for NPMI based on each topic's ten most probable words. We ranked topics within each model by coherence and consistency, then took the median correlation for each corpus. Cosine SemantiC, which compares the topic profiles of nearby words assigned to the same topic, had the highest mean of the seven medians (+0.241). In 982 of 999 shuffles of subject labels within documents, the mean model-level correlation for weighted NPMI fell below its observed value. For cosine SemantiC, the observed mean of the seven medians lay within the central 95% of the shuffled values.
