---
title: "HELIOS: Generative Multi-modal Imputation Preserves Turbulent Instability Signatures in Fusion Plasmas"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02743"
tags: ["HELIOS", "流匹配", "聚变等离子体"]
---

# HELIOS: Generative Multi-modal Imputation Preserves Turbulent Instability Signatures in Fusion Plasmas

HELIOS用自监督流匹配模型对DIII-D多诊断数据任意补全，保留湍流不稳定性等物理信息。

[阅读原文](https://arxiv.org/abs/2612.02743)

## 内容

arXiv:2612.02743v1 Announce Type: new
Abstract: Future fusion systems depend on complementary diagnostics, yet missing measurements can disrupt plasma-state inference. Reconstructing absent waveforms does not establish whether the physical information needed to interpret plasma dynamics is preserved. Here we introduce HELIOS, a self-supervised flow-matching generative model that learns a joint representation of multi-modal DIII-D measurements. Instead of learning fixed diagnostic-to-diagnostic mappings, one model conditionally reconstructs any-to-any diagnostic families from the measurements that remain available. Comparisons with a masked autoencoder highlight how the generative formulation affects within- and cross-diagnostic recoverability. HELIOS also preserves global temperature profile structure and inter-channel turbulent fluctuation relationships that local interpolation can distort. Independently trained models maintain information relevant to edge-localized-mode onset, confinement-state recognition and spatially resolved turbulence inference when supplied with HELIOS-completed measurements. These findings confirm downstream physical-information preservation, rather than waveform similarity alone, as a criterion for generative diagnostic completion and provide a reusable interface between incomplete measurements and specialized plasma models.
