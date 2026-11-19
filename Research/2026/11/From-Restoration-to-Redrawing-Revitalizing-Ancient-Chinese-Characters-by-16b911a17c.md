---
title: "From Restoration to Redrawing: Revitalizing Ancient Chinese Characters by SVG Code Generation and Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24084"
tags: ["ReDraw", "SVG生成", "古文字修复"]
---

# From Restoration to Redrawing: Revitalizing Ancient Chinese Characters by SVG Code Generation and Editing

提出两阶段VLM框架ReDraw，将残损汉字修复转化为SVG代码生成与编辑。

[阅读原文](https://arxiv.org/abs/2611.24084)

## 内容

arXiv:2611.24084v1 Announce Type: new
Abstract: Hanjian manuscripts written on Han Dynasty bamboo and wooden slips are invaluable heritage of ancient Chinese writing but suffer from damaged ink and incomplete strokes. Existing image-to-image restoration methods may alter observed strokes and offer limited control over stroke geometry. Inspired by experts' manual redrawing practices, we address these issues by introducing \textbf{ReDraw}, a two-stage vision-language model(VLM) that reformulates character restoration as Scalable Vector Graphics(SVG) code generation and editing. Stage one targets faithful vectorization of observed strokes geometry or conservative tracing of mildly degraded strokes. Guided by skeleton chain-of-thought reasoning and reinforcement learning with structure-aware rewards, stage two predicts skeletons before contours to redraw severely incomplete strokes by appending paths while keeping existing SVG paths unchanged. To support training, we develop a multi-layer data synthesis pipeline that disentangles ink, material, and degradation to generate 1.2M samples, and derive up to 6,400 adaptation pairs from 320 annotated real glyphs. Experiments demonstrate synthetic restoration performance and adaptability to real Hanjian glyphs. Code and demo will be available upon acceptance.
