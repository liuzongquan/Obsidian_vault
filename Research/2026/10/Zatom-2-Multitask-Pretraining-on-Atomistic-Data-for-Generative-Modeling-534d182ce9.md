---
title: "Zatom-2: Multitask Pretraining on Atomistic Data for Generative Modeling across Domains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11454"
tags: ["Zatom-2", "原子级生成", "多任务预训练"]
---

# Zatom-2: Multitask Pretraining on Atomistic Data for Generative Modeling across Domains

提出Zatom-2原子级生成模型，在OMol25与OMat24约五百万结构上预训练，支持力条件与生成、结构预测任务，微调后蛋白质骨架可设计性由67.8%升至74.8%。

[阅读原文](https://arxiv.org/abs/2610.11454)

## 内容

arXiv:2610.11454v2 Announce Type: replace-cross
Abstract: Unified atomistic modeling has the potential to accelerate discovery in chemistry, materials science, and biology by bridging data-rich chemical domains and data-scarce biological contexts. However, existing generative approaches to atomistic modeling remain highly specialized to scientific disciplines (chemistry vs. biology) or do not leverage both high-volume organic (molecule) and inorganic (material) data for general-purpose pretraining. To this end, we introduce Zatom-2, an atomistic generative model pretrained on approximately five million structures from the OMol25 and OMat24 electronic structure datasets. Zatom-2 features a multiscale Transformer architecture coupled with conditional flow matching that supports force conditioning and foundational pretraining tasks such as generation, structure prediction, and prediction of molecular and material energies and forces. Empirically, Zatom-2 achieves better molecular distribution fidelity than Zatom-1 and achieves strong performance on existing molecule and material generation benchmarks. Zatom-2 demonstrates the ability to control sample generation across low- and high-force regimes, and enhances protein generation in a low-data setting through joint generative-predictive pretraining and transfer learning, increasing protein backbone designability in a length extrapolation setting from 67.8% without pretraining to 74.8% after finetuning on 2,000 protein domains.
