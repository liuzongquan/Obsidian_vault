---
title: "The Value of the CT in the Scores: A Text-Only Baseline and a Multimodal LLM CT Reader on CT-SpatialVQA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03972"
tags: ["CT-SpatialVQA", "医学VLM", "文本基线"]
---

# The Value of the CT in the Scores: A Text-Only Baseline and a Multimodal LLM CT Reader on CT-SpatialVQA

比较纯文本与接入CT查看器的多模态LLM，量化CT图像对空间问答准确率的增益。

[阅读原文](https://arxiv.org/abs/2612.03972)

## 内容

arXiv:2612.03972v1 Announce Type: cross
Abstract: CT-SpatialVQA showed that eight 3D medical vision-language models (VLMs) answer at most 44% of 9,077 spatial questions about chest CT. We ask how much of such a score needs information from the CT itself, rather than general medical knowledge. We ran a general-purpose multimodal large language model (LLM), Claude Opus 5.5, in two ways: Opus blind, which sees only the question text, and the Opus reader, which opens each volume through a small viewer. On 2,270 questions from 405 volumes, one three-model jury judged both, together with the released VLM predictions, without knowing which system wrote an answer. Opus blind scores 60.9%; CT-CHAT, the best published VLM, scores 49.7% under the same jury. The Opus reader scores 68.4%: access to the CT viewer raises jury-scored accuracy by 7.4 percentage points (95% CI 5.6-9.3) over Opus blind. The gain is largest for findings that are not in their usual location. Opus blind names the correct side for 33% of left-sided findings and the Opus reader for 62%, while right-sided findings do not improve; upper-lobe findings rise from 37% to 56%, and lower-lobe ones do not. In our re-run of CT-CHAT, adding the image raises its score by 2.7 points. A blind run of the same model separates the part of a score that comes from knowledge from the part that comes from the CT.
