---
title: "SIRF: A Spec-Internalized Risk Foundation Model for Industrial Content Risk Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.11752"
tags: ["SIRF", "内容风控", "规范内化"]
---

# SIRF: A Spec-Internalized Risk Foundation Model for Industrial Content Risk Control

SIRF将平台风控规范经继续预训练内化到8B模型，Black Recall@P95达71.3%，较SFT基线提升15.1个百分点并已部署。

[阅读原文](https://arxiv.org/abs/2609.11752)

## 内容

arXiv:2609.11752v2 Announce Type: replace
Abstract: For industrial content risk control, the real deployment constraint is not average accuracy but how much risk can be auto-handled under high precision and second-level latency. We present SIRF (Spec-Internalized Risk Foundation Model), which internalizes a platform's complex policies, synthesized without additional human annotation via EntiGraph, MAGA rewriting and account-level chain-of-thought (CoT), into the weights via continued pretraining (CPT), so rules are applied at high precision under an ultra-low-latency, verdict-only deployment. A controlled same-source comparison (Qwen3-8B-SFT vs. SIRF-8B-SFT, identical policy injection and verdict-only output form, differing only in policy-grounded CPT) attributes the gain to internalization: SIRF-8B-SFT reaches 71.3% Black Recall@P95, +15.1pp over the baseline, using only ~70M CPT tokens without harming general ability, and among included, logprob-available models under this interface it matches or exceeds far larger systems. SIRF is deployed as a tree-model adjudication layer (20% more mis-penalized samples recovered) and transfers to a freezing scenario at low cost (~70% relative mis-penalization reduction).
