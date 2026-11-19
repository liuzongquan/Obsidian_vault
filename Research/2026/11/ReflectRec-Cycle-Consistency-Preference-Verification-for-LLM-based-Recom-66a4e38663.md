---
title: "ReflectRec: Cycle-Consistency Preference Verification for LLM-based Recommendation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23969"
tags: ["ReflectRec", "偏好验证", "LLM推荐"]
---

# ReflectRec: Cycle-Consistency Preference Verification for LLM-based Recommendation

ReflectRec用偏好-历史往返验证器评估可恢复性并条件重生成，MovieLens上Hit@10比CoT4Rec-ICL提升16.25/4.46点。

[阅读原文](https://arxiv.org/abs/2611.23969)

## 内容

arXiv:2611.23969v1 Announce Type: new
Abstract: CoT-style LLM recommenders generate a natural-language preference note as a chain-of-thought prefix to ranking, but the note is trusted without verification, and the ranker never consults behaviorally similar users. We propose ReflectRec, organized around a preference-to-history round-trip verifier whose recall score serves as an operational signal of preference-to-history recoverability, enabling conditional regeneration for low-recoverability preferences and selection among regeneration attempts. Around this verifier, we wire a semantic Stage-1 prompt, conditional regeneration, and Forward-Look retrieval that injects future watches of behaviorally similar users as a collaborative hint. On MovieLens-100K and MovieLens-1M, the full pipeline outperforms CoT4Rec-ICL by +16.25 / +4.46 pp Hit@10, with positive gains across all ValScore buckets and three LLM backbones (Qwen3-30B, Qwen2.5-72B, and Llama-3.3-70B). We also observe a similar verifier-guided regeneration pattern on Amazon Electronics.
