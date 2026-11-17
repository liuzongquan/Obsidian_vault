---
title: "Attribute or Abstain: Evaluating Evidence-Grounded Retrieval on the Low-Resource African Business Web"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19900"
tags: ["AfriBiz", "非洲商业网", "证据检索"]
---

# Attribute or Abstain: Evaluating Evidence-Grounded Retrieval on the Low-Resource African Business Web

论文发布AfriBizClaims基准，150个非洲企业查询，发现多步Agent精度68%且对虚构公司误答。

[阅读原文](https://arxiv.org/abs/2611.19900)

## 内容

arXiv:2611.19900v1 Announce Type: new
Abstract: Retrieval-augmented systems that research companies are judged by how much they find, yet in markets where public evidence is sparse, a confident answer without support costs more than no answer. We introduce AfriBizClaims, a benchmark of 150 company-research queries across six African markets in English, French and Portuguese, including queries about fictitious companies that a correct system must decline. Each claim a system makes is judged against the page it cites by an AI judge, checked against a second AI judge from another model family and against two human annotators, and abstentions are scored against answerability labels. We compare BM25 over a pooled corpus, standard web retrieval-augmented generation, and a multi-step agent pipeline (Konexium V1), all using the same language model. The two simple baselines are well attributed: 98% of their judged claims are supported by the page they cite, and they decline every field of every fictitious company. Counting claims about a company other than the one asked about as errors, the agent pipeline's per-query precision is 68%, and it never answers a question about a named company correctly: it substitutes other firms, including for 5 of the 24 fictitious names, and it is the least stable between runs and the most expensive. In the pipeline we evaluated, more steps between the query and the evidence did not buy more grounded answers. We will release the queries, system outputs, labels and short evidence excerpts.
