---
title: "Leveraging Low-Level Symbolic Competences for Unsupervised Grounding in Hallucination Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.05025"
tags: ["SQL接地", "幻觉检测", "RAGTruth"]
---

# Leveraging Low-Level Symbolic Competences for Unsupervised Grounding in Hallucination Detection

让LLM由参考文档构建SQL库做神经符号校验，在RAGTruth与DiaHalu上优于直接预测。

[阅读原文](https://arxiv.org/abs/2609.05025)

## 内容

arXiv:2609.05025v2 Announce Type: replace
Abstract: Hallucination-where a language model generates outputs that are factually incorrect or unsupported by the source-is a major challenge for both prompted and fine-tuned language models. Detecting hallucinations is difficult due to the opaque reasoning processes of LLMs, which often provide little insight into why a model's output may be inaccurate.
In this work, we investigate whether an LLM can use an alternative, low level, symbolic competence such as SQL for unsupervised hallucination detection in some high level task. For this, we make an LLM build an SQL database from reference documents. This SQL database is then used for reasoning over the reference and the sampled response in a hallucination detection pipeline that is grounded in the database, thereby providing a neurosymbolic checkup.
On RAGTruth and DiaHalu hallucination detection datasets, we find that our approach improves on direct prediction and competes with state-of-the-art hallucination detection methods, while not requiring domain-specific fine-tuning. Instead it relies on a low-level general competence already present in LLMs. This warrants further investigation of low-level LLM competences in neurosymbolic approaches.
