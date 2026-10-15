---
title: "Geometric Alignment without Functional Equivalence: A Layer-wise Analysis of the Speech-Text Modality Gap"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.01502"
tags: ["模态差距", "语音LLM", "CKA分析"]
---

# Geometric Alignment without Functional Equivalence: A Layer-wise Analysis of the Speech-Text Modality Gap

对比跨层CKA与逐层答案margin分析四个语音LLM，发现中层表征几何对齐不等于功能等价，晚层注意力分配对答案码分离有因果作用。

[阅读原文](https://arxiv.org/abs/2603.01502)

## 内容

arXiv:2603.01502v2 Announce Type: replace
Abstract: End-to-end speech large language models (LLMs) often answer the same question less accurately from speech than from text, even when the spoken content matches the text prompt. Existing analyses study this modality gap through the geometry of representations and measure how closely speech representations align with text. Geometric alignment gives the gap a measurable form, but it does not show whether the model uses aligned representations in the same way. This work connects representation geometry with answer formation and asks whether geometric alignment implies functional equivalence. We compare cross-layer Centered Kernel Alignment (CKA) with layer-wise answer margins for four open-weight speech LLMs on SpeechMMLU and VoiceBench BBH. In Qwen2.5-Omni and MiniCPM-o, speech and text representations align in middle layers while their late-layer answer margins still differ, so mid-layer alignment does not imply functional equivalence. Qwen2-Audio instead shows weak alignment, which indicates a different failure mode. An attention intervention at fixed input and token count identifies a causal effect of late attention allocation on answer-code separation, a quantity distinct from answer correctness. Compressing the speech signal or its token sequence repairs a subset of the errors that occur only with speech.
