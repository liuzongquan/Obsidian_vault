---
title: "Asymmetric Multimodal Learning: The Alignment Redundancy Bound and Decomposed JEPAs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16639"
tags: ["D-JEPA", "非对称多模态", "部分信息分解"]
---

# Asymmetric Multimodal Learning: The Alignment Redundancy Bound and Decomposed JEPAs

用部分信息分解证明对齐目标丢失模态独有与协同信息，提出D-JEPA分解共享核心与私有纤维。

[阅读原文](https://arxiv.org/abs/2611.16639)

## 内容

arXiv:2611.16639v2 Announce Type: replace-cross
Abstract: Cross-modal alignment is the default objective for multimodal representation learning, but it rests on an implicit assumption: that the two modalities are roughly symmetric views of the same underlying state. We show that this assumption fails on real multimodal data, and that alignment as a sole objective is provably lossy under informational asymmetry. We formalize the failure through Partial Information Decomposition, proving that cross-modal alignment retains at most the redundant information atom and annihilates the modality-unique and synergistic structure on which asymmetric tasks depend. We give the exact PID decomposition of the alignment information bottleneck, characterize its failure regime, and derive a sufficiency condition that any encoder objective must satisfy to preserve all four informational atoms. We then introduce Decomposed JEPA (D-JEPA), which realizes this condition by factorizing each modality's latent space into an aligned shared core and a private fiber anchored by contextual masked prediction. On compositional reasoning benchmarks, alignment-only training undergoes catastrophic semantic collapse on relational queries; D-JEPA prevents this collapse, recovering the referent structure alignment discards, restoring most of the mutual information available from a frozen backbone, and producing positive multimodal synergy where alignment inverts it. Information-theoretic and causal audits confirm that the recovered information is causally localized in the private fibers.
