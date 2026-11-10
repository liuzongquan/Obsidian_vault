---
title: "Reproducible quantum clustering for single-cell transcriptome atlases"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11745"
tags: ["KQE-2", "量子聚类", "单细胞图谱"]
---

# Reproducible quantum clustering for single-cell transcriptome atlases

免训练混合量子-经典框架KQE-2做全转录组聚类，仅量子编码即把发育皮层准确率从0.61提升至0.79。

[阅读原文](https://arxiv.org/abs/2611.11745)

## 内容

arXiv:2611.11745v1 Announce Type: new
Abstract: Current single-cell clustering pipelines discard most genes and can yield inconsistent clusters across random seeds. We introduce KQE-2, a training-free hybrid quantum-classical framework for reproducible whole-transcriptome clustering. KQE-2 maps cells into entanglement-free quantum states, enabling exact feature evaluation on classical hardware and direct checks on a quantum processor. Theoretically, we prove that removing entanglement is necessary and sufficient to bound single-qubit feature variance locally. Practically, while retraining scVI shifted 14% of cells and altered rare-type markers and drug targets, KQE-2 delivered identical biology across runs. On standard highly variable genes, the quantum encoding alone raised accuracy on a developing cortex from 0.61 to 0.79. KQE-2 scales to 11.4 million nuclei on one server, outperforming the compared methods on eight of ten complete atlases (and within the best method's run-to-run range on two), and leads on six even under standard downstream clustering.
