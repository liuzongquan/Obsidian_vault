---
title: "Xetrieval: Explaining Dense Retrieval through Feature Elicitation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29507"
tags: ["Xetrieval", "稠密检索", "稀疏自编码器"]
---

# Xetrieval: Explaining Dense Retrieval through Feature Elicitation

提出Xetrieval，通过辅助视图的特征引出让检索相关语义更显式，再用共享稀疏字典分解为可描述特征并做干预归因。

[阅读原文](https://arxiv.org/abs/2605.29507)

## 内容

arXiv:2605.29507v2 Announce Type: replace
Abstract: Dense retrieval enables effective semantic matching, yet the semantic factors underlying its relevance scores remain opaque. Sparse autoencoders (SAEs) support feature-level explanations by decomposing dense embeddings into sparse semantic features. However, the document semantics underlying a retriever's relevance scores may not be sufficiently explicit in the embeddings to be recovered as interpretable SAE features. We introduce Xetrieval, a framework for explaining dense retrieval through feature elicitation. Feature Elicitors make retrieval-relevant aspects of document meaning more explicit through auxiliary views, facilitating their identification as interpretable SAE features. A shared sparse dictionary learns from these varied representations to express query--document relations through describable features. We assess their influence on relevance scores through interventions on the original document embeddings. Experiments show that Xetrieval yields more interpretable features than an SAE baseline and identifies feature sets with a stronger influence on the retriever's scores. Task-level feature modulation further demonstrates more effective retrieval steering. These findings highlight the value of feature elicitation for relevance attribution and retrieval steering.
