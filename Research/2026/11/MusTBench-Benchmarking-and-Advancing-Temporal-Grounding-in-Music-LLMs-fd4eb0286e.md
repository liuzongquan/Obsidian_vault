---
title: "MusTBench: Benchmarking and Advancing Temporal Grounding in Music LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.29300"
tags: ["MusTBench", "音乐时序", "LALM"]
---

# MusTBench: Benchmarking and Advancing Temporal Grounding in Music LLMs

发布MusTBench音乐时序grounding基准，并提出四阶段MusT训练配方改善LALM。

[阅读原文](https://arxiv.org/abs/2605.29300)

## 内容

arXiv:2605.29300v3 Announce Type: replace-cross
Abstract: Recent Large Audio-Language Models (LALMs) have demonstrated promising abilities in understanding musical content. However, whether their responses are grounded in the correct temporal regions of the audio remains underexplored. This limitation is particularly critical for music understanding, where key information often occurs as temporally localized events, such as instrument entries and rhythmic transitions. To address this gap, we introduce MusTBench, a reliable benchmark with stem-wise data and music-expert validation designed to evaluate temporal grounding in LALMs through five temporally grounded question-answering tasks. To further improve temporal grounding in existing models, we propose MusT, a novel four-stage temporal optimization recipe spanning music encoder adaptation, LLM adaptation, LLM supervised fine-tuning, and RL-based optimization. Experiments on MusTBench show that existing LALMs face challenges in precise temporal grounding, while MusT consistently improves performance across different LALM backbones and scales. These results highlight temporal grounding as an important challenge in current LALMs and provide a benchmark and training recipe that may support future research on temporally grounded music understanding.
