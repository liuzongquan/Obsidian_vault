---
title: "REFLEX: RNA Ensemble Generation via Flexibility-Calibrated Stochastic Bridge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26261"
tags: ["REFLEX", "RNA构象", "扩散模型"]
---

# REFLEX: RNA Ensemble Generation via Flexibility-Calibrated Stochastic Bridge

论文提出 REFLEX，用柔性校准的 SE(3) 随机桥由序列生成 RNA 构象集合，改善覆盖与精度权衡。

[阅读原文](https://arxiv.org/abs/2610.26261)

## 内容

arXiv:2610.26261v3 Announce Type: replace
Abstract: RNA molecules often function through multiple experimentally observed conformational states. A central challenge is to capture ensemble diversity without sacrificing structural fidelity: samples may collapse toward averaged representative structures or drift into unsupported conformational regions. We introduce REFLEX (RNA Ensemble generation calibrated by FLEXibility), a sequence-conditioned generator for RNA backbone-frame ensembles based on a heteroscedastic stochastic bridge on SE(3). During training, experimental B-factors calibrate residue-wise bridge widths, exposing each observed conformer through local perturbation neighborhoods with residue-specific scales while keeping constrained regions sharper. A learned flexibility condition guides the bridge-field network to recover target conformer-specific frames from these calibrated noisy states. At inference, REFLEX uses only the input sequence, requiring no MSA-subsampling heuristics. On a multi-conformer RNA benchmark, REFLEX achieves the best precision-recall trade-off for ensemble coverage across evaluation thresholds, while recovery-stress ablations indicate gains in target-frame recovery under stronger perturbations.
