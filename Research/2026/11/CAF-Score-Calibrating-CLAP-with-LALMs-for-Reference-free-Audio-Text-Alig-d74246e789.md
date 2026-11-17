---
title: "CAF-Score: Calibrating CLAP with LALMs for Reference-free Audio-Text Alignment Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.19615"
tags: ["CAF-Score", "音频文本对齐", "CLAP"]
---

# CAF-Score: Calibrating CLAP with LALMs for Reference-free Audio-Text Alignment Evaluation

用大型音频语言模型校准CLAP的无参考音文对齐指标，三个人工标注基准上更贴近人类判断。

[阅读原文](https://arxiv.org/abs/2603.19615)

## 内容

arXiv:2603.19615v2 Announce Type: replace-cross
Abstract: While Large Audio-Language Models (LALMs) have advanced audio understanding and generation, robustly evaluating audio-text alignment remains difficult: reference-based metrics require costly annotations, while Contrastive Language-Audio Pretraining (CLAP)-based reference-free metrics frequently overlook syntactic errors and fine-grained details. We propose CAF-Score, a reference-free metric that calibrates CLAP's coarse-grained semantic alignment with the fine-grained comprehension and syntactic awareness of LALMs. Because CAF-Score scores an audio-text pair symmetrically, one configuration applies to both alignment directions: audio captioning evaluation (the BRACE benchmark) and text-to-audio (TTA) generation evaluation (the RELATE and PAM benchmarks), with a single fusion weight selected once on BRACE and transferred without re-tuning. Across all three human-annotated benchmarks, CAF-Score improves agreement with human judgments over standalone CLAP in the large majority of CLAP-LALM combinations (and in all combinations with the strongest LALM backbone), and outperforms standalone LALM metrics on the main captioning benchmark. It also remains competitive with reference-based metrics in challenging scenarios.
