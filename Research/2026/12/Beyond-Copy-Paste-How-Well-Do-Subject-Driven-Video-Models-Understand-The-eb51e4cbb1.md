---
title: "Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38456"
tags: ["主体驱动视频", "锚定评测", "身份保持"]
---

# Beyond Copy-Paste: How Well Do Subject-Driven Video Models Understand Their Subjects?

提出锚定评测要求模型推断未见内容，七个模型中排名大发变化，常规评分与复制能力相关r=0.91。

[阅读原文](https://arxiv.org/abs/2611.38456)

## 内容

arXiv:2611.38456v1 Announce Type: cross
Abstract: Subject-driven video generation aims to produce videos that incorporate user-provided reference subjects. Current evaluation uses free generation followed by reference-similarity scoring, which rewards a shortcut: models can score highly by reproducing visible cues from the references while avoiding transformations that would test whether the subject is truly preserved beyond the conditioning input. We design anchored evaluation: controlled settings in which generation is anchored to held-out targets of the same subject. Each probe withholds target content from the model's conditioning, so success requires using the references to infer unseen content, rather than copy-pasting what was given. We instantiate two probes. (1) Viewpoint control specifies target geometry via depth-based warping, leaving occluded regions that the model must complete using subject appearance from the references. (2) Degradation-recovery corrupts held-out videos showing the subject in real-world contexts that differ from the references, then recovers them conditioned on those references; recovery requires cross-context generalization of identity and inference of state dynamics. Both probes need only lightweight changes to the inference loop of flow-matching models, require no retraining, and generalize across architectures. Across seven strong models, rankings shift sharply: VACE-14B ranks first conventionally, but Phantom-14B, ranked last, leads under anchored evaluation. Moreover, conventional scores strongly correlate with the gain from providing ground-truth references (Pearson r = 0.91), suggesting they largely measure copying ability. Human comparisons further show that anchored scores align much better with human judgments than conventional scores. Analysis reveals distinct failure modes: copy-paste models drift at unseen viewpoints, and no model adaptively balances copying and generalization.
