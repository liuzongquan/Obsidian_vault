---
title: "Where Language Lives: Investigating Code-Switching Across Modalities in Small Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03605"
tags: ["语码转换", "视觉语言模型", "注意力头"]
---

# Where Language Lives: Investigating Code-Switching Across Modalities in Small Vision-Language Models

用梯度头重要性比较同一句文本与渲染图像在四个小VLM中的处理，发现语言重要头重叠度主要随解码器谱系变化。

[阅读原文](https://arxiv.org/abs/2612.03605)

## 内容

arXiv:2612.03605v1 Announce Type: new
Abstract: Code-switching is the alternation between two languages within a single utterance. It happens constantly in everyday speech and text, and increasingly in images too, such as a screenshot of a Hinglish tweet or a photo of a handwritten note. In vision-language models (VLMs), we do not know whether a model reads that text using the same attention heads it would use for plain text tokens, or whether reading language through pixels calls on a different set of heads entirely. We are not aware of prior work that tests this directly for code-switched content, comparing the same sentence as text and as a rendered image at head-level granularity. We test this with a three-condition design (A = text, B = image+query, C = image-only) on real Hindi-English and Spanish-English code-switched sentences, rendered as images and evaluated across four open, sub-3B VLMs spanning three decoder lineages. Using gradient-based head-importance scoring (LAHIS), we find that two of the four models keep text and image pathways separate, one nearly merges them for Hindi, and one shows no strong pattern either way. All four vision encoders can already tell Latin from Devanagari script by their first layer, though how well varies widely across models (0.63-0.99 peak balanced accuracy). Which heads a model treats as language-important tracks decoder lineage more closely than vision encoder or language competence. The overlap falls as lineage distance grows, from 18 of 20 shared heads for a same-lineage pair down to zero for the most distant pair. With only four models, this is an observation rather than an independently replicated finding. Zero-ablating these heads shifts output script well above a random-head control in every model tested, which indicates these heads causally affect the output script rather than merely correlating with it. We release the pipeline, the code-switched corpus, and the per-head results.
