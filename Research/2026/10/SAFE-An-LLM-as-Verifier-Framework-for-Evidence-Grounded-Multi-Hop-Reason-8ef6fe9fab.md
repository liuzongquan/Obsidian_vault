---
title: "SAFE: An LLM-as-Verifier Framework for Evidence-Grounded Multi-Hop Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.01993"
tags: ["SAFE", "多跳QA", "KG三元组"]
---

# SAFE: An LLM-as-Verifier Framework for Evidence-Grounded Multi-Hop Reasoning

把推理拆为知识图谱三元组形式的原子单元并在生成中逐步核验，多跳QA准确率平均提升8.8个百分点。

[阅读原文](https://arxiv.org/abs/2604.01993)

## 内容

arXiv:2604.01993v4 Announce Type: replace-cross
Abstract: Multi-hop QA benchmarks often reward Large Language Models (LLMs) for spurious correctness, where models reach correct answers through invalid intermediate reasoning. We propose SAFE, an LLM-as-verifier framework for evidence-grounded multi-hop QA. Rather than judging only the final answer after generation, SAFE verifies reasoning during generation by checking intermediate steps against the provided passages and previous reasoning trajectory. To make this process checkable, SAFE decomposes reasoning into atomic, evidence-grounded units represented with Knowledge Graph (KG) triples. At train-time, SAFE verifies benchmark supervision under KG-grounded constraints and constructs reliable verifier training data. At inference-time, an external verifier checks each generated step, identifies invalid reasoning, and provides correction feedback before errors propagate. Across three multi-hop QA benchmarks, SAFE improves accuracy by 8.8 pp on average. These results show that evidence-grounded multi-hop QA benefits from shifting LLM-based evaluation from post-hoc answer judgment to stepwise reasoning verification.
