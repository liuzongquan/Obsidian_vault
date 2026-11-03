---
title: "FactorSpec: Serving Exact Relational Constraints as Speculative Drafts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02297"
tags: ["FactorSpec", "投机解码", "结构化输出"]
---

# FactorSpec: Serving Exact Relational Constraints as Speculative Drafts

FactorSpec将关系约束编译为因子图作为投机草稿，在SGLang中解码快1.43倍、有效记录吞吐高13.9倍。

[阅读原文](https://arxiv.org/abs/2611.02297)

## 内容

arXiv:2611.02297v1 Announce Type: cross
Abstract: Speculative decoding speeds up LLM serving by drafting tokens that the target model verifies in one pass, and its gain grows with the drafts the target accepts. Structured outputs should be an ideal case, because much of a record follows from relations among its fields: an itinerary's days follow from its cities' stays and flights. Serving engines, however, draft such text by proposing it from the prompt or a learned head, and their grammar masks enforce only syntax, so the model must satisfy the relations, which it violates: on NATURAL PLAN's trip problems, Qwen3-8B writes a valid itinerary for 10%, and retries that name the violated relation raise this to 14%. We present FactorSpec, which serves exact relational constraints as speculative drafts. FactorSpec compiles a JSON Schema and its relations into a factor graph with an exact feasibility check, drafts every token the constraint determines as certain, verifies each request at a width chosen for it, and computes the masks in worker processes outside the scheduler while the GPU runs. In SGLang, its drafts yield up to 10.5 tokens per verify step, up to 1.9x those of the fastest n-gram drafter, and it decodes up to 1.43x faster than speculators tuned per load, at a grammar mask's cost; it also leads in vLLM. Because every record is also valid, it serves up to 13.9x the valid records per GPU-second of syntax-only baselines.
