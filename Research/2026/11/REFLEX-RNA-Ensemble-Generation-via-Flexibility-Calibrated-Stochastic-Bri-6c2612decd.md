---
title: "REFLEX: RNA Ensemble Generation via Flexibility-Calibrated Stochastic Bridge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.26261"
tags: ["REFLEX", "RNA构象", "随机桥"]
---

# REFLEX: RNA Ensemble Generation via Flexibility-Calibrated Stochastic Bridge

提出基于SE(3)异方差随机桥的RNA构象集合生成器REFLEX，用实验B因子校准桥宽，在多构象基准上取得最佳覆盖-精度权衡。

[阅读原文](https://arxiv.org/abs/2610.26261)

## 内容

arXiv:2610.26261v4 Announce Type: replace
Abstract: RNA molecules often function through multiple experimentally observed conformational states. A central challenge is to capture ensemble diversity without sacrificing structural fidelity: samples may collapse toward averaged representative structures or drift into unsupported conformational regions. We introduce REFLEX (RNA Ensemble generation calibrated by FLEXibility), a sequence-conditioned generator for RNA backbone-frame ensembles based on a heteroscedastic stochastic bridge on SE(3). During training, experimental B-factors calibrate residue-wise bridge widths, exposing each observed conformer through local perturbation neighborhoods with residue-specific scales while keeping constrained regions sharper. A learned flexibility condition guides the bridge-field network to recover target conformer-specific frames from these calibrated noisy states. At inference, REFLEX uses only the input sequence, requiring no MSA-subsampling heuristics. On a multi-conformer RNA benchmark, REFLEX achieves the best precision-recall trade-off for ensemble coverage across evaluation thresholds, while recovery-stress ablations indicate gains in target-frame recovery under stronger perturbations.
