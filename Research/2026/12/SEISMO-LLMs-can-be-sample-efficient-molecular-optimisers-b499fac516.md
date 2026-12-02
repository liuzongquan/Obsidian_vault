---
title: "SEISMO: LLMs can be sample-efficient molecular optimisers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.00663"
tags: ["SEISMO", "分子优化", "样本效率"]
---

# SEISMO: LLMs can be sample-efficient molecular optimisers

提出SEISMO分子优化LLM智能体，利用子分分解与特征归因等解释性反馈提升样本效率。

[阅读原文](https://arxiv.org/abs/2602.00663)

## 内容

arXiv:2602.00663v4 Announce Type: replace
Abstract: Optimising molecules to achieve desired properties is a central bottleneck across the chemical sciences, particularly in the pharmaceutical industry, where it underlies the discovery of new drugs. Since molecular property evaluation often relies on costly and rate-limited oracles, such as experimental assays, molecular optimisation must be highly sample-efficient. To address this, we introduce SEISMO, an LLM agent for inference-time molecular optimisation that turns information routinely available alongside the oracle score, but discarded by existing methods, into an explicit guidance signal. By conditioning each proposal on the full optimisation trajectory and on explanatory feedback derived from post-hoc explainability methods, we consistently increase sample efficiency across a wide range of drug-discovery-relevant tasks compared to existing optimisers as well as zero-shot LLM generation, with gains growing as explanatory feedback is enriched. In practice, medicinal chemists can inspect the agent's reasoning and intervene to steer generation in natural language, keeping them central to molecular optimisation projects.
Scientific Contribution: We introduce SEISMO, a trajectory-conditioned LLM agent for molecular optimisation that, unlike prior work, requires neither populations or batches, nor fine-tuning. Rather than treating the oracle as a scalar black box, SEISMO incorporates context such as sub-score decompositions, feature attributions, and structural-similarity differences as a novel machine-readable learning signal. We show that this setup substantially improves sample efficiency over existing methods on a range of drug-discovery tasks.
