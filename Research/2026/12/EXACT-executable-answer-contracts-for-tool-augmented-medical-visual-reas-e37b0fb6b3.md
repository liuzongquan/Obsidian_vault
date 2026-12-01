---
title: "EXACT: executable answer contracts for tool-augmented medical visual reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39450"
tags: ["EXACT", "医学视觉问答", "答案契约"]
---

# EXACT: executable answer contracts for tool-augmented medical visual reasoning

提出免训练的可执行答案契约框架，在DeepTumorVQA上较直接推理提升3.76-8.16百分点。

[阅读原文](https://arxiv.org/abs/2611.39450)

## 内容

arXiv:2611.39450v1 Announce Type: new
Abstract: Reliable medical image reasoning requires connecting anatomical observations and quantitative evidence to the conclusions they support. While multimodal large language models (MLLMs) can leverage specialized imaging tools to acquire such evidence, free-form tool use leaves the relationship between evidence and candidate answers implicit. We introduce EXACT, a training-free contract-execution harness that compiles candidate answers into a shared bounded program with explicit evidence requirements and option-specific predicates. These contracts guide targeted evidence acquisition, organize tool observations in a typed evidence ledger, and enable deterministic answer admission when one option is supported and all alternatives are refuted. On DeepTumorVQA, EXACT improves accuracy over direct inference by 3.76-8.16 percentage points across five general-purpose and medical backbones. It further achieves gains of 4.97 and 2.74 percentage points over same-tool ReAct on Qwen3.5-9B and Hulu-Med-7B, respectively. Fixed-evidence replay across three backbones independently demonstrates a 0.88-0.96-point improvement from deterministic admission. These results establish executable answer contracts as a practical mechanism for grounding CT visual question answering in verifiable evidence. Codes will be released upon publication.
