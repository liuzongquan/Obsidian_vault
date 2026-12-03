---
title: "Evaluating Communicative Success in Machine-Translated Conversation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.19885"
tags: ["口译智能体", "机器翻译评测", "沟通成功率"]
---

# Evaluating Communicative Success in Machine-Translated Conversation

论文提出基于场景清单的口译对话评测框架，在四种语言六个语言对上评测10种口译配置，发现语用与文化层面比语义更难。

[阅读原文](https://arxiv.org/abs/2609.19885)

## 内容

arXiv:2609.19885v2 Announce Type: replace
Abstract: Interpreter agents built on machine translation (MT) increasingly mediate live conversation, yet existing MT metrics cannot measure whether the translated message is understood and enables communication. We introduce a reusable, context-grounded checklist framework that evaluates interpreter-mediated text conversation across semantic, pragmatic, and cultural-social layers, capturing aspects missed by conventional MT metrics to serve as a closer proxy to evaluate communicative success. The framework supports both single-turn evaluation and interactive multi-turn simulations, scoring individual turns alongside overall conversational outcomes. We validate our approach via human validation, controlled perturbations, and cross-judge comparisons. Using this framework, we benchmark 10 interpreter setups across Arabic, Bengali, Indonesian, and Korean, covering 6,000 OpenSubtitles scenarios in 12 single-turn directions and multi-turn dialogues across all 6 language pairs. Under the main judge and two independent checklist generators, pragmatic and cultural-social criteria are harder than semantic, while conventional metrics overlook critical failures among stronger interpreters. Finally, prompt ablations show that scenario context and cultural adaptation drive LLM advantages over dedicated MT models. Together, our framework and benchmark offer a more faithful, communication-grounded proxy for evaluating conversational interpreter agents.
