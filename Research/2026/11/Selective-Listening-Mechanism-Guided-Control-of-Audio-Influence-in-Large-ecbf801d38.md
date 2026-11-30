---
title: "Selective Listening: Mechanism-Guided Control of Audio Influence in Large Audio-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11196"
tags: ["ICAP-Gate", "音频语言模型", "门控"]
---

# Selective Listening: Mechanism-Guided Control of Audio Influence in Large Audio-Language Models

提出ICAP-Gate，按指令条件门控音频语言模型的晚期音频通路，无关音频影响率最多降34.1%。

[阅读原文](https://arxiv.org/abs/2610.11196)

## 内容

arXiv:2610.11196v2 Announce Type: replace-cross
Abstract: Large audio-language models (LALMs) combine audio understanding with language reasoning for multimodal tasks. However, recent works show that LALMs can answer a reasoning question correctly from text alone yet get the same question wrong when task-irrelevant audio is added. The challenge is to keep text reasoning stable in the presence of irrelevant audio while preserving audio use for tasks whose instructions explicitly demand it. In this work, we first use paired prediction analysis and targeted interventions to identify model-specific late audio pathways whose attenuation reduces decision drift in text reasoning. Fixed attenuation at the same sites raises word error rates during transcription. We therefore introduce Instruction-Conditioned Audio Pathway Gating (ICAP-Gate), which attenuates each model's selected pathway for text reasoning and leaves it unchanged when the task instruction matches an explicit audio-demand cue, using one generation per query. We further complement Influence Rate with Answer Flip to capture changes in correctness and answer identity relative to text-only predictions. Compared with ungated inference, ICAP-Gate lowers both measured rates in all 16 ARC and MMLU settings across four LALMs, with maximum relative reductions of 34.1% in Influence Rate and 29.6% in Answer Flip, while matching ungated word error rates on LibriSpeech. Code is available at: https://github.com/sunyulin0421/Selective\_Listening
