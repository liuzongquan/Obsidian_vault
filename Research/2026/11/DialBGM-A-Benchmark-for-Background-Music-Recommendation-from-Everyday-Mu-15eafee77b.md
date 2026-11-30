---
title: "DialBGM: A Benchmark for Background Music Recommendation from Everyday Multi-Turn Dialogues"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07895"
tags: ["DialBGM", "背景音乐推荐", "多轮对话基准"]
---

# DialBGM: A Benchmark for Background Music Recommendation from Everyday Multi-Turn Dialogues

发布对话条件化背景音乐推荐基准DialBGM，含1200段对话与人类偏好排序，零样本下所有多模态大模型Hit@1不超过35%。

[阅读原文](https://arxiv.org/abs/2604.07895)

## 内容

arXiv:2604.07895v2 Announce Type: replace
Abstract: Background music (BGM) selection that fits natural human conversation is common in media production, yet automating it remains largely unaddressed. We introduce dialogue-conditioned BGM recommendation, the task of selecting non-intrusive music that fits a multi-turn conversation, even when the conversation contains no explicit music descriptors. We present DialBGM, a benchmark of 1,200 open-domain daily dialogues, each paired with four candidate music clips and human preference rankings under three suitability criteria: relevance, non-intrusiveness, and consistency. In our primary zero-shot candidate-ranking benchmark, no audio-language or multimodal LLM exceeds 35% Hit@1, and inter-model ordinal agreement stays low (Kendall's $\tau\_b < 0.4$). We then train a lightweight supervised score head on three multimodal LLM backbones; all improve over zero-shot, and two reach 0.49-0.52 Hit@1 under a dialogue-level split. These results suggest that DialBGM provides learnable supervision for dialogue-conditioned BGM preference, while track-disjoint generalization remains future work. DialBGM provides a benchmark for discourse-aware BGM recommendation, supporting both retrieval-based and generative model evaluation.
