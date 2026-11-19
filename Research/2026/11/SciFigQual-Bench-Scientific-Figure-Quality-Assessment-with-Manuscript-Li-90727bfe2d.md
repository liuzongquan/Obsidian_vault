---
title: "SciFigQual-Bench: Scientific Figure Quality Assessment with Manuscript-Linked Context"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27084"
tags: ["SciFigQual-Bench", "科学图表", "多模态评测"]
---

# SciFigQual-Bench: Scientific Figure Quality Assessment with Manuscript-Linked Context

发布SciFigQual-Bench，将论文配图与标题及引用段落绑定，分维度评测视觉清晰度、一致性与误导风险。

[阅读原文](https://arxiv.org/abs/2607.27084)

## 内容

arXiv:2607.27084v4 Announce Type: replace-cross
Abstract: Scientific figure quality is bound to the manuscript: a crop can be visually clear and still contradict its caption or the paragraph that cites it. Most image quality assessment and chart-understanding methods target a detached visual surface or a question-answering score, rather than alignment among the figure, its caption, and the citing text. A single end-to-end prompt that sees the image and the text together still mixes what is visible with what the caption and the citing paragraph claim, so fluent wording can raise a visual score and missing text can be treated as low quality. To address this gap, we introduce SciFigQual-Bench, a manuscript-linked benchmark for published CS-conference figures that binds each figure to its caption and to index-resolved citing paragraphs, and scores visual clarity, layout, caption consistency, context consistency, and misleading risk, leaving a dimension unevaluated when its evidence is absent. SFQ-Agent reads the image and the text in separate calls and records modality-specific evidence. A cross-modal judge scores caption and citing-text alignment from those reports, and a deterministic runner keeps the visual scores, sets misleading risk by a fixed rule, and applies the written caps, so each dimension follows the rubric instead of a single end-to-end prompt. Experiments comparing this staged judge with single-pass and OCR-sidecar protocols find the closest point-estimate fit to mean human ratings under staged judging, while the gap between protocols remains small. Caption consistency remains the main gap, and agreement with the rater mean answers a different question from agreement among human raters. Project page: https://frankdengai.github.io/SciFigQual-Bench/
