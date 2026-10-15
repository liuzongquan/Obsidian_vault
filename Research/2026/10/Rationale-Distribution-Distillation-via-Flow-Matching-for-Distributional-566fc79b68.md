---
title: "Rationale Distribution Distillation via Flow Matching for Distributional Continuous Latent Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19871"
tags: ["RDD", "流匹配蒸馏", "潜在推理"]
---

# Rationale Distribution Distillation via Flow Matching for Distributional Continuous Latent Reasoning

提出理由分布蒸馏RDD，用条件流匹配学习固定长度潜在推理序列并做query内mixup，答案覆盖率优于点值潜在推理基线。

[阅读原文](https://arxiv.org/abs/2610.19871)

## 内容

arXiv:2610.19871v1 Announce Type: new
Abstract: Sampling multiple chain-of-thought rationales from a language model can uncover correct solutions missed by a single attempt. However, these rationales are typically lengthy, making repeated autoregressive generation costly. Continuous latent reasoning offers a compact alternative, but point-valued methods condition repeated answer sampling on a single rationale, which can limit exploration of diverse paths and answer coverage. We thus propose rationale distribution distillation (RDD), training a conditional flow over fixed-length latent sequences by distilling from multiple textual reasoning paths. Furthermore, we expand the distillation targets through within-query mixup, interpolating between complete latent rationales for the same query. The flow nonautoregressively generates the entire latent sequence, and a frozen language model autoregressively decodes answers from sampled rationale contexts. Empirically, the resulting distributional reasoner achieves higher answer coverage than the evaluated point-valued latent reasoning baselines, particularly on advanced mathematical tasks.
