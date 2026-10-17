---
title: "Discovering state-of-the-art quantum circuits with large language models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22367"
tags: ["量子电路", "LLM进化搜索", "Toffoli数"]
---

# Discovering state-of-the-art quantum circuits with large language models

用LLM提出电路、独立评估器打分的进化框架，8个任务中7个显著降低Toffoli与量子比特数。

[阅读原文](https://arxiv.org/abs/2610.22367)

## 内容

arXiv:2610.22367v1 Announce Type: cross
Abstract: Significant efforts are currently being directed toward the implementation of large-scale quantum information processors, but realizing useful quantum advantage also requires the development of efficient quantum algorithms. While for many practical problems the dominant resource costs are associated with a small set of computational primitives, optimizing them in the quantum setting presents unique challenges, including a reversibility constraint absent from ordinary classical computation. Here we introduce an evolutionary framework in which large language models (LLMs) propose circuit designs and an independent evaluator verifies and scores them. We apply this framework to tasks spanning numerical computation, chemistry, optimization, quantum simulation, and number theory. In seven of the eight tasks, the discovered circuits significantly reduce both Toffoli and qubit counts relative to the state of the art. In the eighth, the search discovers a new reversible architecture for prime-field modular inversion. By handling reversibility differently, the architecture makes divsteps -- a classical algorithm previously impractical for reversible integer arithmetic -- viable and substantially improves the Toffoli-qubit trade-off for modular inversion. These results open the door for evaluator-guided LLM co-design of new algorithmic structures for quantum computation.
