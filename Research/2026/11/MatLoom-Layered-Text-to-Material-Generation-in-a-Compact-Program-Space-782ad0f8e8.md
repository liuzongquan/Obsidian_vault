---
title: "MatLoom: Layered Text-to-Material Generation in a Compact Program Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.40322"
tags: ["MatLoom", "材质生成", "程序空间"]
---

# MatLoom: Layered Text-to-Material Generation in a Compact Program Space

提出MatLoom分层文本到材质程序语言，用LLM生成可解释材质程序，并在141个提示上优于三种扩散基线。

[阅读原文](https://arxiv.org/abs/2609.40322)

## 内容

arXiv:2609.40322v2 Announce Type: replace-cross
Abstract: Material generation should produce not only an appearance, but also the rules that construct it. We introduce MatLoom, a compact, layer-oriented language for text-to-material generation with pretrained language models. Each program composes alpha-masked layers whose shared spatial expressions define coverage and physically based rendering (PBR) channels, making dependencies between patterns, color, and relief explicit. A standalone interpreter evaluates the program into material maps, while the source retains named fields and layer parameters for subsequent authoring. Without task-specific fine-tuning, our pipeline uses parser-guided repair and preview-based critique to revise material designs, then searches noise seeds while keeping each candidate's remaining source fixed. On a curated benchmark of 141 prompts evaluated with six backbones, our best-performing configuration achieves higher mean scores than three diffusion baselines on all four flat-layout prompt-alignment metrics, and the margin persists on seven of the eight metric-layout cells under feasible equal-budget selection including best-of-10 sampling with the same quick scorer, with staged CLIPScore a statistical tie. A per-metric oracle bound over the same ten samples, which requires test labels, narrows the judge margins to 6.1 points flat and a staged statistical tie. Its initial programs already exceed all three baselines on mean BLIPScore, before critique or seed search. Retained programs have a median length of 21 lines when pooled across backbones. In a blind four-way comparison involving 30 participants and 20 prompts, our renders receive 59.2% of choices, compared with 19.3% for the most-preferred baseline. Compact executable programs thus offer a way to generate prompt-aligned materials while retaining their construction as part of the asset.
