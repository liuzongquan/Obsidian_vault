---
title: "A Knowledge-Base-Grounded Framework for Task-Agnostic Semantic Communication via In-Context LLM Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04878"
tags: ["语义通信", "冻结LLM", "知识库"]
---

# A Knowledge-Base-Grounded Framework for Task-Agnostic Semantic Communication via In-Context LLM Decoding

让冻结的现成LLM充当语义通信推理引擎，借助知识库将感知信息转为token，无需重训。

[阅读原文](https://arxiv.org/abs/2612.04878)

## 内容

arXiv:2612.04878v1 Announce Type: new
Abstract: Existing semantic communication systems are powerful but limited by their task-specific design, requiring costly retraining for new applications and lacking the ability to interpret high-level instructions. The advent of large language models (LLMs) offers a path toward task-agnostic communication, yet these models cannot natively comprehend non-textual source messages or physical channel conditions. Existing approaches bridge this gap with costly task-specific fine-tuning or auxiliary modules, which compromises the goal of a universal system. This paper introduces the first framework that enables a frozen, off-the-shelf LLM to act as the core reasoning engine for semantic communication, eliminating the need for any model retraining. Our key innovation is a knowledge-base-grounded tokenization process that translates raw perceptual messages and channel state information directly into the LLM's native vocabulary. This translation allows the LLM to reason about the source content, transmission conditions, and on-the-fly task requirements within a single, unified prompt. This grounds the model's abstract textual knowledge in the physical world. Extensive experiments show that the proposed approach generalizes across downstream tasks, remains interpretable, and is robust to channel conditions.
