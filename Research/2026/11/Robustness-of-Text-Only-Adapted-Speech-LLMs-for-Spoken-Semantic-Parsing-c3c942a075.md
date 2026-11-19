---
title: "Robustness of Text-Only Adapted Speech LLMs for Spoken Semantic Parsing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.21453"
tags: ["语音LLM", "口语语义解析", "噪声鲁棒性"]
---

# Robustness of Text-Only Adapted Speech LLMs for Spoken Semantic Parsing

在等量文本监督下比较Speech LLM与ASR-LLM级联的口语语义解析鲁棒性，强噪声下语音模型更优且推理更快。

[阅读原文](https://arxiv.org/abs/2606.21453)

## 内容

arXiv:2606.21453v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) are increasingly used to generate structured outputs from natural language instructions, including semantic frames and function calls. When the input is speech, this task becomes spoken semantic parsing, which can be performed using either Speech LLMs or ASR-LLM cascades. Although both approaches can be adapted with text-only task supervision, their relative robustness to acoustic degradation remains unclear. We compare these approaches under matched text-form supervision using 3B and 7B models across three datasets, evaluated on clean speech and babble noise at five SNR levels. Results show that Speech LLMs generally achieve better performance in command understanding, intent prediction, and function calling, particularly under severe noise, while improvements in fine-grained entity prediction are less consistent. An additional evaluation shows that Speech LLMs achieve lower average inference time per sample than ASR-LLM cascades at both model scales.
