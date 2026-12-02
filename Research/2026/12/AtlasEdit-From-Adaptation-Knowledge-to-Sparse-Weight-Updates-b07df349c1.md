---
title: "AtlasEdit: From Adaptation Knowledge to Sparse Weight Updates"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00475"
tags: ["AtlasEdit", "稀疏权重补丁", "语言规划"]
---

# AtlasEdit: From Adaptation Knowledge to Sparse Weight Updates

AtlasEdit让语言模型提出区域编辑方案，再由数值优化实现为稀疏权重补丁，八项迁移平均目标精度提升8.09点。

[阅读原文](https://arxiv.org/abs/2612.00475)

## 内容

arXiv:2612.00475v1 Announce Type: new
Abstract: Data-driven training equips specialized visual models to perform tasks, while much knowledge about environmental change and how to respond remains expressed in natural language. Language models can draw on this knowledge to propose adaptation strategies, but high-level strategies do not directly specify changes to a model's numerical parameters. We introduce AtlasEdit, which connects language-based planning with data-driven adaptation through explicit regional edit programs. A support-only Weight Atlas summarizes model diagnostics to ground planning in local evidence. A language model proposes regional edit quotas and weight-selection rules, and numerical optimization uses labeled target examples to realize these plans as sparse weight patches. Target validation and source-retention screening determine patch deployment. The adapted model runs independently of the language model at inference. We evaluate 36 corruption conditions and eight cross-domain settings in 2D image and 3D point-cloud classification. Under shared screening across the eight ImageNet-R and PointDA-10 transfers, AtlasEdit improves mean target accuracy by 8.09 percentage points, compared with 6.61 for FourierFT, the strongest evaluated baseline on this measure. In one synthetic-to-real transfer, AtlasEdit deploys a patch to a GPU-resident model $56$--$162\times$ faster than four baselines with accepted updates. The same interface produces patches that pass screening and improve target accuracy with both a proprietary GPT planner and an open-weight DeepSeek planner. AtlasEdit provides an executable, testable path from language-based adaptation knowledge to specialized-model updates.
