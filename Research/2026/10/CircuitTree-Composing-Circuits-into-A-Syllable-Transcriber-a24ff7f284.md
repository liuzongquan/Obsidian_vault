---
title: "CircuitTree: Composing Circuits into A Syllable Transcriber"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12520"
tags: ["CircuitTree", "电路组合", "音节转写"]
---

# CircuitTree: Composing Circuits into A Syllable Transcriber

提出CircuitTree电路组合算法，将HuBERT音素电路组合成音节分类器，开音节转写准确率64.8%。

[阅读原文](https://arxiv.org/abs/2610.12520)

## 内容

arXiv:2610.12520v1 Announce Type: cross
Abstract: The goal of circuit discovery is to decompose a monolithic neural network into tiny modular subnetworks which are interpretable in the sense that each does an identifiable subtask. We develop a practical method for composing arbitrarily many circuits into a single model. We propose a greedy, density-scaled composition algorithm that overcomes limitations of previous attempts to compose circuits by naive union, then generalize it to $N$ circuits via CircuitTree, a new data structure built on a $\Theta(N\log N)$ tree-compose schedule. We compose circuits pruned from HuBERT for classifying individual phonemes into a syllable classifier, a capability none of the 39 phoneme circuits has individually. Chaining CircuitTrees into a hierarchy-of-circuits pipeline, we transcribe open syllables at 64.8\% accuracy, within 1.2 points of a 66.0\% ceiling that shares no circuitry at all, with 99.5\% of circuit components shared.
