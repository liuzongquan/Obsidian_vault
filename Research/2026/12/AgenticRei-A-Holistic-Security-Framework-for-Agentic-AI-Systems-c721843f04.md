---
title: "AgenticRei:A Holistic Security Framework for Agentic AI Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04095"
tags: ["AgenticRei", "Agent治理", "策略推理"]
---

# AgenticRei:A Holistic Security Framework for Agentic AI Systems

AgenticRei用Rei策略语言与确定性本体推理器对Agent动作做鉴权、义务与审计，已与OpenClaw集成。

[阅读原文](https://arxiv.org/abs/2612.04095)

## 内容

arXiv:2612.04095v1 Announce Type: new
Abstract: Agentic AI systems that invoke tools can be induced, for example by injected content, to take actions outside of their intended authority. However, prompt-level safeguards rely on the agent to follow security instructions. Basic tool allowlists, on the other hand, cannot express the conditions under which a particular action is authorized. In real enterprise deployments, runtime security governance has to evaluate proposed actions against explicit policies. In addition to verified attributes, policies can refer to operational contexts. Governance also needs to handle obligations that may arise when an action is permitted. This paper describes AgenticRei, our framework for holistic and verifiable governance of Agentic AI, which integrates authentication and fine-grained authorization. It supports controlled delegation and auditing. We also present the current prototype of AgenticRei and its initial integration with OpenClaw. Our approach separates governance policies from application code, enabling policies to be inspected, updated, and enforced independently of agent implementations. A deterministic, ontology-based policy reasoner evaluates proposed actions and provides explicit justifications for authorization decisions. Identity, roles, and approvals are established through signed credentials from trusted issuers. This allows authorization decisions to depend on verified evidence rather than assertions made by the agent. We use the Rei policy language to represent permissions, prohibitions, obligations, and dispensations over attributes of agents, tools, inputs, requests, and their operational context and environment.
