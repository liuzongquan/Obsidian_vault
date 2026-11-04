---
title: "ReVi: Recursive Recap Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03674"
tags: ["ReVi", "小说转视频", "多智能体"]
---

# ReVi: Recursive Recap Video Generation

提出双循环多智能体框架ReVi，按先编辑后生成直接从小说生成受时长预算约束的解说视频，质量与时长达标优于基线。

[阅读原文](https://arxiv.org/abs/2611.03674)

## 内容

arXiv:2611.03674v1 Announce Type: cross
Abstract: Novels tell rich stories, but their textual form cannot directly present the sights and sounds of the worlds they describe. Film adaptations offer an audiovisual experience but require substantial production effort and viewing time; film recaps are shorter but depend on existing footage. Neither route directly provides a concise audiovisual account of a novel. We therefore study novel-to-recap video generation: producing a self-contained, source-grounded audiovisual retelling directly from a novel within a fixed viewing-time budget. This task requires compressing the story while preserving causal connections, allocating sufficient time to retained events, and aligning narration with newly generated visuals. We propose ReVi, a dual-loop multi-agent framework guided by edit first, generate second. Its Inner Loop plans story content, narration time, and corresponding shots before video generation. Across novels, its Outer Loop performs recursive self-improvement by revising both the editing policy and the meta policy that governs its revision. Experiments on two evaluation sets show that ReVi improves recap quality and duration compliance over representative baselines, with human ratings and multi-round improvement results providing further support.
