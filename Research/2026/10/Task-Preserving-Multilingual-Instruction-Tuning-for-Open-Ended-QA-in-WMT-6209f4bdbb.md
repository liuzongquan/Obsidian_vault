---
title: "Task-Preserving Multilingual Instruction Tuning for Open-Ended QA in WMT 2026 MIST"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29926"
tags: ["WMT 2026", "多语言指令", "QA-OEG"]
---

# Task-Preserving Multilingual Instruction Tuning for Open-Ended QA in WMT 2026 MIST

描述WMT 2026多语言指令任务提交，用LoRA和任务保持本地化数据适配Qwen3-8B开放问答。

[阅读原文](https://arxiv.org/abs/2610.29926)

## 内容

arXiv:2610.29926v1 Announce Type: new
Abstract: This paper describes our submission to the WMT 2026 Multilingual Instruction Shared Task. We adapt Qwen3-8B with LoRA using organiser-provided data, EuroAlpaca, a multilingual instruction dataset created through task-preserving localisation, and CrossEuroAlpaca, a cross-lingual augmentation that assigns different source and target languages to instructions, contexts and responses. Our system targets open-ended question answering (QA-OEG) in ten shared-task languages represented in the auxiliary data. Under matched decoding, adaptation improves the mean Gemma-4 judge score on target-language QA-OEG by 7.8% relative to the base model. On an additional evaluation using the Aya Evaluation Suite across all shared-task languages, it yields relative gains of 41.5% in macro-averaged ROUGE-L and 2.9% in BERTScore-F1, with larger improvements in target languages. However, these gains are task- and language-specific. Gemma-4 scores improve for QA-OEG and summarisation in the target languages but decline for context-grounded QA there and across all three tasks in the non-target languages.
