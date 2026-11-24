---
title: "Bi-Refine: Semantic Verification-Guided Progressive Refinement for Moment Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30055"
tags: ["Bi-Refine", "语义验证", "时刻检索"]
---

# Bi-Refine: Semantic Verification-Guided Progressive Refinement for Moment Retrieval

Bi-Refine将时刻检索建模为闭环验证与细化，用可靠性门控抑制不可靠语义反馈。

[阅读原文](https://arxiv.org/abs/2611.30055)

## 内容

arXiv:2611.30055v1 Announce Type: new
Abstract: Moment Retrieval (MR) aims to identify the temporal segment in an untrimmed video that corresponds to a natural language query. Existing approaches commonly refine temporal predictions within the localization pathway, without explicitly verifying candidate-level semantic consistency. Moreover, directly reusing semantic scores as feedback can cause over-correction when the verification signal is unreliable. To address these issues, we propose Bi-Refine, a semantic verification-guided progressive refinement framework that formulates MR as a closed-loop verification-and-refinement process. A Heuristic Localization Branch first generates candidate moments, while a Semantic Verification Branch evaluates their query consistency in a semantically enriched latent space. Query supervision further trains the verifier with the same candidate moment but different queries, encouraging it to distinguish the matched query from semantically similar mismatched queries. The resulting verification features are incorporated into a Progressive Refinement Loop that updates both query representations and multimodal features. To suppress potentially harmful updates, a lightweight reliability estimator gates query updates and reweights candidate contributions in feature feedback. A convergence-based adaptive stopping strategy additionally terminates unnecessary refinement during inference. Experiments on three standard MR benchmarks demonstrate the effectiveness and state-of-the-art performance of our method.
