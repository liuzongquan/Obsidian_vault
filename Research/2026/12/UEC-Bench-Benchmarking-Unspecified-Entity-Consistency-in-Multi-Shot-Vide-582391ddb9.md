---
title: "UEC-Bench: Benchmarking Unspecified Entity Consistency in Multi-Shot Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39393"
tags: ["UEC-Bench", "多镜头视频", "实体一致性"]
---

# UEC-Bench: Benchmarking Unspecified Entity Consistency in Multi-Shot Video Generation

提出UEC-Bench用智能体流水线评估多镜头视频中提示未指定实体的身份、属性和关系一致性。

[阅读原文](https://arxiv.org/abs/2611.39393)

## 内容

arXiv:2611.39393v1 Announce Type: new
Abstract: Generating coherent multi-shot videos requires more than following textual instructions: visual content must remain consistent across the whole sequence, even when it is not explicitly specified in the prompts. Yet, existing evaluations largely focus on prompt-specified content, and the consistency of unspecified entities that emerge during generation still lacks automatic, entity-level evaluation. In this paper, we introduce UEC-Bench (Unspecified Entity Consistency Benchmark), a benchmark for systematically evaluating entity consistency in multi-shot video generation, with a particular focus on entities beyond explicit prompt specifications. UEC-Bench evaluates both prompt-specified and unspecified entities, capturing whether generated videos faithfully follow textual constraints while preserving coherent entity identities, attributes, and relationships both within and across shots. To enable comprehensive evaluation, we develop an agent-based pipeline that first identifies the entities in the generated videos, including those unspecified in the prompts. It then detects two kinds of issues, video-prompt alignment issues and intra-video alignment issues, and scores them in three dimensions: prompt alignment for the former, and intra-shot and inter-shot consistency for the latter. Agent-based assessments are further cross-checked by a dedicated verifier, and the three dimensions are aggregated into a unified score. Using UEC-Bench, we systematically evaluate a diverse set of multi-shot video generation models, revealing unspecified entity consistency challenges that are overlooked by prompt-centric evaluation.
