---
title: "Dissociating word retrieval from semantic control in lesioned language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02466"
tags: ["语义痴呆", "Qwen3-MoE", "病灶模拟"]
---

# Dissociating word retrieval from semantic control in lesioned language models

在Qwen3-30B-A3B上做靶向专家与注意力头切除，分离词汇提取与语义控制，复现语频效应与线索获益。

[阅读原文](https://arxiv.org/abs/2612.02466)

## 内容

arXiv:2612.02466v1 Announce Type: new
Abstract: Semantic dementia (SD) and semantic aphasia (SA) impair the same semantic tasks, yet whether their clinical markers reveal lost knowledge or inaccessible knowledge remains debated because natural lesions rarely isolate one function. We used these markers to locate and lesion components of a pretrained mixture-of-experts language model (Qwen3-30B-A3B-Instruct-2507), a simulated patient with known damage. Removing seven experts and one attention head lowered the probability of the correct name, given the concept's definition, most for rare words while comprehension stayed intact, the frequency effect of SD, and made naming rely more on a cue giving the name's first two letters. Removing four attention heads impaired choosing which of two words goes with a probe word when the wrong word was close in meaning. Applied only where the model writes its answer, this lesion made misleading cues more costly while correct cues helped as before, the semantic control deficit of SA. Size-matched random lesions produced neither pattern. In an exploratory second model, Phi-3.5-MoE, sets with both effects emerged, although only its retrieval set matched the main model on the other tasks. The lesions missed the associative naming errors and larger cue benefit of SA, and only a lesion optimized toward a damaged semantic hub made the same concepts fail in naming and comprehension, the profile of lost knowledge, and then only weakly. In this model, word retrieval and semantic control depend on separable components, and a frequency effect and cue benefit can arise with intact knowledge. Failing the same concepts across tasks and gaining little from cues remain the candidate markers of lost knowledge.
