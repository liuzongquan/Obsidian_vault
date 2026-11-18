---
title: "NONSENSE: Non-Semantic Strings Expose Semanticity Gaps in Dense Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22353"
tags: ["NONSENSE", "稠密检索", "语义性缺口"]
---

# NONSENSE: Non-Semantic Strings Expose Semanticity Gaps in Dense Retrieval

提出黑盒稀疏编辑探针生成无语义字符串，在五个BEIR数据集上常超过检索器最佳相关段落得分。

[阅读原文](https://arxiv.org/abs/2611.22353)

## 内容

arXiv:2611.22353v1 Announce Type: cross
Abstract: Dense retrieval is central to modern search, question answering, and retrieval-augmented generation, where high similarity is often treated as evidence of semantic relevance. We examine how far this assumption can be stressed. NONSENSE is a black-box sparse-edit probe that constructs visibly non-semantic strings while forbidding query-term copying, optimizing only the dense similarity between a query and the string. Across five BEIR-style datasets and three popular single-vector retrievers, these strings frequently outscore the retriever's own best judged query-relevant passage (QRP), and often rank first in the full corpus. The result indicates a semanticity gap in the evaluated dense retrievers: nearest-neighbor status can be separated from passage-like meaning. These findings highlight the importance of evaluating dense retrievers not only by whether they retrieve relevant documents, but also by how reliably their similarity scores reflect semantic evidence.
