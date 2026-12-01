---
title: "Seeing and Solving Are Not Enough for Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.33694"
tags: ["StateLens", "视觉语言模型", "组合失败"]
---

# Seeing and Solving Are Not Enough for Vision-Language Models

提出StateLens诊断VLM抽取、求解与组合错误，发现组合失败占直接回答错误的40.2%至75.6%，并提出Parallax改进。

[阅读原文](https://arxiv.org/abs/2609.33694)

## 内容

arXiv:2609.33694v2 Announce Type: replace
Abstract: Vision-language models (VLMs) answer visual questions by extracting visual information from an image and reasoning over it. However, final-answer accuracy cannot tell whether an error arises from extraction, solving, or combining the two. To investigate this issue, we propose StateLens, which reverses conventional question construction by first verifying the visual information sufficient to determine the answer and then generating questions from it. On each constructed question, StateLens evaluates extraction, solving, and direct answering separately, and further decouples chain-of-thought (CoT) supervision into visual facts and derivations. Across five VLMs, composition failures, where extraction and solving both succeed yet direct answering fails, account for 40.2-75.6% of direct-answering errors on StateLens ChartQA and remain frequent across multi-structure and scene tasks. Moreover, writing visual facts before the answer repairs 90.2-99.6% of these failures, explicit derivations mainly benefit multi-step arithmetic, and correct answers can still rely on wrong visual facts. Motivated by these findings, we propose Parallax, which pairs direct answering with a reasoning challenger and learns when to trust reasoning through source-bound answer verification against the image. On the original ChartQA benchmark, Parallax improves accuracy from 86.68% to 91.44%, outperforming CoT prompting, native thinking, and larger VLMs. On the StateLens ChartQA benchmark, it further recovers 98.8% of repairable composition failures.
