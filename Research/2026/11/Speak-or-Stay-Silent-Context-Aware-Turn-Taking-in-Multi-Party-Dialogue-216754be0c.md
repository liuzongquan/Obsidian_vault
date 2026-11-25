---
title: "Speak or Stay Silent: Context-Aware Turn-Taking in Multi-Party Dialogue"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.11409"
tags: ["轮次决策", "多方对话", "语音AI"]
---

# Speak or Stay Silent: Context-Aware Turn-Taking in Multi-Party Dialogue

研究多说话人对话中的上下文感知轮次决策，构建12万对话基准并提出带推理轨迹的微调，平衡准确率提升最多23个百分点。

[阅读原文](https://arxiv.org/abs/2603.11409)

## 内容

arXiv:2603.11409v2 Announce Type: replace
Abstract: Existing voice AI assistants treat every detected pause as an invitation to speak. This works in dyadic dialogue, but in multi-party settings, where an AI assistant participates alongside multiple speakers, pauses are abundant and ambiguous. An assistant that speaks on every pause becomes disruptive rather than useful. In this work, we formulate context-aware turn-taking: at every detected pause, given the full conversation context, our method decides whether the assistant should speak or stay silent. We introduce a benchmark of over 120K labeled conversations spanning three multi-party corpora. Evaluating eight recent large language models, we find that they consistently fail at context-aware turn-taking under zero-shot prompting. We then propose a supervised fine-tuning approach with reasoning traces, improving balanced accuracy by up to 23 percentage points. Our findings suggest that context-aware turn-taking is not an emergent capability; it must be explicitly trained.
