---
title: "Language-Oriented Semantic Modeling for Target Language Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26317"
tags: ["目标语种提取", "语义建模", "SI-SDR"]
---

# Language-Oriented Semantic Modeling for Target Language Extraction

用语言感知提示与参数高效微调生成目标语种语义表示，融入提取模型后在CommonVoiceMix上最高提升1.16 dB SI-SDR。

[阅读原文](https://arxiv.org/abs/2611.26317)

## 内容

arXiv:2611.26317v1 Announce Type: new
Abstract: Target Language Extraction (TLE) aims to isolate speech in a target language from multilingual mixtures. Existing approaches primarily rely on acoustic modeling with language identity labels, which provide only coarse categorical guidance. In this work, we propose a language-oriented semantic modeling framework that augments acoustic extraction with language-specific semantic representations. A pre-trained speech semantic model is adapted via language-aware prompt conditioning and parameter-efficient fine-tuning to generate target-language-focused semantic representations from the mixture. {These capture high-level semantic structure of the acoustics and they} are integrated into the extraction model to provide structured semantic guidance beyond identity labels. Experiments on the CommonVoiceMix dataset show that incorporating semantic representations consistently improves over acoustic-only baselines, achieving up to 1.16 dB SI-SDR gain.
