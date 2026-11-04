---
title: "PROSE: Preservation-Constrained Selective Editing for Guilty Bias in Legal Judgment Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04921"
tags: ["PROSE", "法律判决预测", "有罪偏见"]
---

# PROSE: Preservation-Constrained Selective Editing for Guilty Bias in Legal Judgment Prediction

构建11478对法律对照案例，提出保留约束的低秩选择性编辑，在Qwen3-8B与GLM4-9B上修复有罪偏见。

[阅读原文](https://arxiv.org/abs/2611.04921)

## 内容

arXiv:2611.04921v1 Announce Type: new
Abstract: Legal judgment prediction models may retain a guilty verdict after a legally decisive condition has been altered such that the specified charge is no longer established. We study this guilty bias via selective repair over matched charge-established and charge-not-established cases, where the unsupported verdict should change while its supported counterpart remains stable. We construct CAIL-MC, a legally reviewed dataset of 11,478 matched pairs covering 261 Chinese criminal charges. Held-out activation interventions show that contrasts learned from correctly resolved pairs transfer to false-guilty cases, but target-reaching interventions can also damage matched supported-guilty decisions. Motivated by this observation, we introduce PROSE, which reconstructs case-specific targets from a training-derived residual geometry, aligns them with a local margin-descent signal, attenuates supported-guilty-sensitive components, and realizes bounded targets through a preservation-regularized low-rank parameter update. Across Qwen3-8B and GLM4-9B, PROSE achieves stronger pairwise safe repair and evidence sensitivity, while preserving standard single-pass inference.
