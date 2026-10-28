---
title: "A Benchmark for Controllable Speaking-Style Captioning in Audio-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33036"
tags: ["StyleInstructCaps", "说话风格描述", "音频语言模型"]
---

# A Benchmark for Controllable Speaking-Style Captioning in Audio-Language Models

提出可控说话风格描述任务与StyleInstructCaps基准，发现强指令遵循不等于扎实风格理解。

[阅读原文](https://arxiv.org/abs/2610.33036)

## 内容

arXiv:2610.33036v2 Announce Type: replace-cross
Abstract: Speaking-style captioning (SSC) aims to generate natural language descriptions of how speech is delivered, capturing paralinguistic attributes such as vocal timbre, prosody, and expressivity. Many downstream applications, including conversational AI agents, controllable speech generation, and large-scale audio annotation, require dimension-specific style captions that describe targeted aspects of speech (e.g., speaker traits, emotion, or delivery style), rather than a single undifferentiated description. However, existing work lacks a unified formulation for controllable speaking-style captioning. We address this gap by formulating SSC as an instruction-following audio-language task, where explicit instructions specify the speaking-style dimensions to be described. We introduce StyleInstructCaps, the first standardized benchmark for controllable speaking-style captioning in audio-language models. StyleInstructCaps provides a dataset and evaluation framework that measures metadata groundedness, hallucination, instruction-following ability, generalization to unseen instructions and audio datasets, and speaker-style consistency. Across nine state-of-the-art audio-language models, we find that strong instruction-following ability does not necessarily imply grounded speaking-style understanding, and that SSC-specific instruction-diverse training substantially improves groundedness, controllability, and speaker consistency.
