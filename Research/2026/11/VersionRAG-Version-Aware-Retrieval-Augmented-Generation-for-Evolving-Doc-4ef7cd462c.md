---
title: "VersionRAG: Version-Aware Retrieval-Augmented Generation for Evolving Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.08109"
tags: ["VersionRAG", "版本检索", "RAG"]
---

# VersionRAG: Version-Aware Retrieval-Augmented Generation for Evolving Documents

提出版本感知RAG系统VersionRAG，按版本谱系路由查询，问答准确率最高达94.4%。

[阅读原文](https://arxiv.org/abs/2510.08109)

## 内容

arXiv:2510.08109v2 Announce Type: replace-cross
Abstract: Versioned corpora hold the same fact in mutually contradicting states, and the version identifier contributes only a weak signal for embedding similarity to separate them. Therefore, a Retrieval-Augmented Generation (RAG) system, when asked about a single version, usually retrieves all versions with similar scores. The result is that the answer can be arbitrary, rather than the correct one. To address this problem, we present VersionRAG, which models a text corpus as an explicit version lineage and routes queries to the relevant versions by intent. We evaluate our approach on two new datasets: VersionQA-Software (869 questions, 882 document versions) and VersionQA-Legal (547 questions, 355 versions of amended UK legislation). VersionRAG is the most accurate system in both domains across four LLMs and four baselines, reaching up to 94.4% accuracy in the question-answering task. Our ablations show that the version lineage alone contributes +21 to +47 points over flat retrieval. A change layer built on it adds a further +12 to +15 points on explicit-change and +21 to +36 on implicit-change questions. We find that indexing the changes in the documents is critical and outperforms both generic entity graphs and temporal entity graphs.
