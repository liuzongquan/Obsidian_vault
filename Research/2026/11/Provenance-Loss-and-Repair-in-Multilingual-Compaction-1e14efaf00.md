---
title: "Provenance Loss and Repair in Multilingual Compaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31668"
tags: ["上下文压缩", "多语言", "信息溯源"]
---

# Provenance Loss and Repair in Multilingual Compaction

研究多语言对话压缩中的属性溯源丢失，提出写入、驱逐前校验与读取三阶段免训练修复，问答F1提升9-53分。

[阅读原文](https://arxiv.org/abs/2611.31668)

## 内容

arXiv:2611.31668v1 Announce Type: cross
Abstract: Conversational assistants compact older messages into short notes and evict the originals. When the note's language requires a distinction that English leaves open, such as Spanish adjective gender (agotado vs. agotada), messages that omit or explicitly state that attribute can yield the same note. After eviction, later turns cannot tell them apart: taking the inflected form literally asserts an attribute the user never gave, whereas discounting it as routine grammar discards one the user did give. We propose a training-free repair across writing, pre-eviction verification and reading. The writer marks unstated attributes with paired forms (e.g., agotado/a), a likelihood check before eviction rewrites unsupported single forms into paired ones, and the reader trusts remaining single forms as stated facts. On five Qwen3.5 and Gemma-4 models, eviction cuts recall of stated attributes from 90% to 34% in question answering (QA); our repair raises F1 (which penalizes both errors) on every model, by 9-53 points in QA and 12-40 points in agent handovers.
