---
title: "Quantifying the Generation Modality Gap in Speech-Text Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.14743"
tags: ["语音文本模型", "模态差距", "语义连贯"]
---

# Quantifying the Generation Modality Gap in Speech-Text Language Models

构建统一生成评测比较纯语音、纯文本与语音文本模型，发现联合建模显著提升语义连贯但音素指标改善有限。

[阅读原文](https://arxiv.org/abs/2609.14743)

## 内容

arXiv:2609.14743v3 Announce Type: replace
Abstract: Pure speech language models often lag behind text and speech-text language models in generating coherent content, but this gap is difficult to quantify because speech and text systems are typically evaluated with different metrics and trained on different data. We study the speech-text modality gap in a family of spoken language models, based on flow matching for continuous acoustic feature generation. We construct a unified generation-based evaluation suite that compares speech-only, text-only, and speech-text language models trained on matched data distributions and evaluated in matched generation settings. We evaluate generated continuations along multiple dimensions: semantic coherence, measured by transcribing generated speech and scoring it with a reference language model; local phonetic structure, measured by phone n-gram distributional statistics; speaker consistency and acoustic quality; and emotion-based distributional metrics. Across datasets, we find that joint speech-text modeling substantially improves semantic coherence. However, the improvement is not uniform across metrics: phone-level metrics change only modestly, speaker similarity and predicted quality are lower for speech-text continuations, while emotion-based distributional metrics improve. Compared with larger-scale speech-only models, our speech-text model closes much of the scaling gap in transcript-based semantic coherence, suggesting that text provides an efficient semantic training signal for spoken language modeling.
