---
title: "ReX-GG: a LLM Ensemble Pipeline for Relation-extraction and Graph Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41901"
tags: ["LLM集成", "关系抽取", "因果图"]
---

# ReX-GG: a LLM Ensemble Pipeline for Relation-extraction and Graph Generation

提出轻量LLM集成流水线，用JSON结构化输出与匿名互评排序抽取关系并生成因果图，用户研究感知准确率0.778。

[阅读原文](https://arxiv.org/abs/2610.41901)

## 内容

arXiv:2610.41901v1 Announce Type: new
Abstract: Current LLM ensemble frameworks focus on multi-step setups with additional modules for answer ranking, often opting for token and span analysis rather than structured outputs, leading to heavyweight architectures with potential fail states along the pipeline. Faster, lighter solutions are more vulnerable to hallucination propagation and can lack output control in more complex pipelines. This paper proposes a customisable, lightweight ensemble workflow of coordinated Large Language Models that leverages JSON-structured outputs and anonymous peer-review ranking to mitigate hallucinatory outputs and single-model failure points. The pipeline is demonstrated on a relation extraction task applied to popular science articles in English, targeting four ontologically-grounded relation types (strong causation, weak causation, contrastive, and compositional), with semantic node canonicalisation and interactive, colour-coded HTML causal graphs as the final output. Performance is evaluated through an anonymous user study, achieving an average perceived accuracy of 0.778 against a human-annotated gold standard. The modular architecture supports flexible deployment across both API-based and in-house LLM setups, and the full framework is released under an open license to foster reproducibility and collaborative research.
