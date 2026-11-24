---
title: "DUET: Dual-MDL Unsupervised Entropy-Trie Segmentation for Low-Resource Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30273"
tags: ["DUET", "形态切分", "低资源语言"]
---

# DUET: Dual-MDL Unsupervised Entropy-Trie Segmentation for Low-Resource Languages

提出无监督DUET形态切分算法，在SIGMORPHON 2023低资源设置下词素F1优于基线。

[阅读原文](https://arxiv.org/abs/2611.30273)

## 内容

arXiv:2611.30273v1 Announce Type: new
Abstract: Morphological segmentation, the task of decomposing words into constituent morphemes, becomes particularly challenging under extreme data scarcity, a regime that can arise in language documentation and linguistic reasoning. This difficulty stems from existing approaches' reliance on annotated data, external resources, or recurring patterns that emerge only in larger corpora. To address this limitation, we propose Dual-MDL Unsupervised Entropy-Trie Segmentation (DUET), a deterministic unsupervised algorithm that decouples structural candidate generation from statistical candidate ranking. DUET combines branching entropy with recursive paradigm discovery to generate linguistically plausible candidate segmentations, then ranks them using a dual minimum description length (MDL) criterion: a corpus-level objective rewards morpheme reuse, while a construction-tree objective guards against over-segmentation. On the SIGMORPHON 2023 interlinear glossing shared task, DUET outperforms unsupervised baselines in Morpheme F1 under both the standard and simulated extremely low-resource settings, while providing broader candidate coverage. Augmenting prompts with DUET segmentations improves performance on a linguistic reasoning benchmark, yielding the best overall results among the evaluated segmentation methods.
