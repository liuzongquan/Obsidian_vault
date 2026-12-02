---
title: "BioAVNav: Emulating Biological Multisensory Integration in a Hierarchical Framework for Audio-Visual Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01439"
tags: ["BioAVNav", "视听导航", "多感官融合"]
---

# BioAVNav: Emulating Biological Multisensory Integration in a Hierarchical Framework for Audio-Visual Navigation

提出仿生分层视听导航框架BioAVNav，以一致性门控与PFC式控制器筛选多感官证据，在多源环境中提升导航成功率与效率。

[阅读原文](https://arxiv.org/abs/2612.01439)

## 内容

arXiv:2612.01439v1 Announce Type: new
Abstract: Audio--visual navigation in multi-source environments requires an embodied agent to determine whether auditory and visual observations refer to the target, reject salient distractors, and retrieve useful history during long-horizon search. Existing methods often fuse modality-specific observations and memory features without explicitly modeling target-conditioned cross-modal congruency or selective information regulation, leading to false confirmation and redundant exploration. We propose BioAVNav, a bio-inspired hierarchical framework with two components. A congruency gate inspired by the superior temporal sulcus (STS) scores audio--visual event pairs using target identity, spatial agreement, and task-schema relevance, enhancing target-consistent evidence while suppressing incongruent pairs. A controller inspired by the prefrontal cortex (PFC) uses the task goal and inferred scene schema to filter current multi-sensory evidence and query multi-scale spatial memory for decision-relevant history. Experiments in multi-source environments show that BioAVNav improves navigation success, action efficiency, path efficiency, and target localization over representative baselines. Ablation studies confirm that both components contribute to these improvements, while further analyses show that the model forms scene-consistent task schemas and assigns higher readout weights to decision-relevant memories. Overall, BioAVNav provides a structured approach to target-conditioned multi-sensory regulation for embodied navigation under partial observability.
