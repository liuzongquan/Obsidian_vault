---
title: "A Negotiation-Aware Hybrid LLM Framework for Intent Interpretation and Service Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40161"
tags: ["意图解析", "服务发现", "云服务"]
---

# A Negotiation-Aware Hybrid LLM Framework for Intent Interpretation and Service Discovery

提出协商感知混合LLM框架，将自然语言意图精炼、冲突检测并结构化为TOSCA模板以发现云服务。

[阅读原文](https://arxiv.org/abs/2610.40161)

## 内容

arXiv:2610.40161v1 Announce Type: new
Abstract: Increasingly, users express their needs as natural-language intents rather than structured requests. These intents may be incomplete, high-level, or internally conflicting. A conflicting intent either violates fundamental properties of the cloud paradigm or states mutually inconsistent requirements. Classical composition approaches are designed for structured, low-level, and complete requests. They cannot interpret such intents, discover suitable services from provider catalogs, or negotiate conflicting requirements with users. To address this gap, we propose a negotiation-aware framework for intent interpretation and service discovery. The framework first refines the natural-language intent and dynamically detects conflicts. It then structures the intent into a provider-independent TOSCA template. For each specification, it retrieves candidate service offers through deterministic matching grounded in cloud provider offerings. Some conflicts arise during interpretation. Other requirements prove unsatisfiable during discovery. Both are resolved through iterative natural-language negotiation with the user. We evaluate the framework on 70 diverse intents against single-shot and enhanced-prompting baselines. It improves recall and F1 for both conflict detection and service discovery. It also eliminates hallucinated offers and resolves conflicts at a cost proportional to their number.
