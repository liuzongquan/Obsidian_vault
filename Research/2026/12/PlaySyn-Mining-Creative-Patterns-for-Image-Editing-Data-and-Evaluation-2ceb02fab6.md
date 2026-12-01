---
title: "PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40655"
tags: ["PlaySyn", "创意图像编辑", "PlayBench"]
---

# PlaySyn: Mining Creative Patterns for Image Editing Data and Evaluation

提出PlaySyn，从真实编辑挖掘创意模式构建10万级数据与PlayBench，提升编辑趣味性。

[阅读原文](https://arxiv.org/abs/2611.40655)

## 内容

arXiv:2611.40655v1 Announce Type: new
Abstract: Creative image editing has two failure modes: an output can satisfy every instruction and still look dull, or look striking and lose the person's identity. Existing editing datasets mostly cover atomic operations, so they rarely capture recurring creative patterns. We build PlaySyn-100K, 105,724 reference-guided samples from patterns mined from about 1.5M real edits. For each pattern, we record a CreativeDNA (visual hook, contrast, story, required edits, and reference roles) and turn it into a CreativeBrief that fixes what must change and what must be preserved. We instantiate each brief with new references, generate candidates, and keep only those that pass fidelity, identity, anatomy, OCR, and quality checks. PlayBench adds 2,050 frozen tasks with Pointwise hard gates and position-randomized Pairwise comparison. On PlayBench, MOSS-Image-Edit-PlaySyn and Qwen-Image-2.1-PlaySyn-LoRA are both preferred over Qwen-Image-2.1 for image quality and interestingness. Mining real edits for reusable patterns, rather than using the raw interactions as training pairs, is therefore a useful source of supervision for creative editing.
