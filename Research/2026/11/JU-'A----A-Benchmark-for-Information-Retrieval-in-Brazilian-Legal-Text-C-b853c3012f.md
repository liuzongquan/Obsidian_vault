---
title: "JU\\'A -- A Benchmark for Information Retrieval in Brazilian Legal Text Collections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.06098"
tags: ["JUÁ", "巴西法律检索", "基准"]
---

# JU\'A -- A Benchmark for Information Retrieval in Brazilian Legal Text Collections

发布巴西法律信息检索基准JUÁ，覆盖判例、立法和监管检索，评估词法、稠密和BM25重排管线，显示领域适配在JUÁ-Juris增益最明显。

[阅读原文](https://arxiv.org/abs/2604.06098)

## 内容

arXiv:2604.06098v3 Announce Type: replace-cross
Abstract: Legal information retrieval in Portuguese remains difficult to evaluate systematically because available datasets differ widely in document type, query style, and relevance definition. We present JU\'A, a public benchmark for Brazilian legal retrieval designed to support more reproducible and comparable evaluation across heterogeneous legal collections. More broadly, JU\'A is intended not only as a benchmark, but as a continuous evaluation infrastructure for Brazilian legal IR, combining shared protocols, common ranking metrics, fixed splits when applicable, and a public leaderboard. The benchmark covers jurisprudence retrieval as well as broader legislative, regulatory, and question-driven legal search. We evaluate lexical, dense, and BM25-based reranking pipelines, including a domain-adapted Qwen embedding model fine-tuned on JU\'A-aligned supervision. Results show that the benchmark is sufficiently heterogeneous to distinguish retrieval paradigms and reveal substantial cross-dataset trade-offs. Domain adaptation yields its clearest gains on the supervision-aligned JU\'A-Juris subset, while BM25 remains highly competitive on other collections, especially in settings with strong lexical and institutional phrasing cues. Overall, JU\'A provides a practical evaluation framework for studying legal retrieval across multiple Brazilian legal domains under a common benchmark design.
