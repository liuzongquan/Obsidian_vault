---
title: "Sfumato Supervision: Learning Instance Segmentation with Noisy Labels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2406.10891"
tags: ["CB-LNL", "噪声标签", "实例分割"]
---

# Sfumato Supervision: Learning Instance Segmentation with Noisy Labels

提出CB-LNL结合轮廓内外证据修正标注，在COCO/LVIS审计及人工、SAM2、程序化噪声基准上减少有害修正。

[阅读原文](https://arxiv.org/abs/2406.10891)

## 内容

arXiv:2406.10891v4 Announce Type: replace
Abstract: Instance segmentation requires precise object masks, yet both human annotators and promptable models can produce unreliable contours. A high prediction loss near a contour does not necessarily indicate an annotation error: valid edges can also be uncertain. Inspired by Leonardo da Vinci's \emph{sfumato}, which softens transitions between a subject and its surroundings, we introduce \textbf{\texttt{CB-LNL} (Copula-Boundary Learning with Noisy Labels)}. Rather than judging each contour pixel alone, CB-LNL combines foreground evidence inside the mask with background evidence outside it to guide local supervision and annotation repair. We ground this approach in an audit of paired COCO and LVIS annotations, and introduce benchmarks covering human annotations, weak-prompt SAM2 masks, and controlled corruptions in natural and driving scenes. Controlled comparisons show improved training on procedural contour noise and fewer harmful edits than direct teacher-mask replacement. Paired-seed and frozen-prediction evaluations reveal how these benefits depend on the annotation source, supporting separate assessment of category and contour reliability.
