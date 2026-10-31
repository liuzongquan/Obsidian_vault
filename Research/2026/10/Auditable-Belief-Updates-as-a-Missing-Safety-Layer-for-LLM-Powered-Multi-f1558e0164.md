---
title: "Auditable Belief Updates as a Missing Safety Layer for LLM-Powered Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38869"
tags: ["EB-MAS", "信念更新", "多智能体安全"]
---

# Auditable Belief Updates as a Missing Safety Layer for LLM-Powered Multi-Agent Systems

论文提出显式信念多智能体系统EB-MAS，用结构化信念状态和认知防火墙约束弱证据驱动的信念更新。

[阅读原文](https://arxiv.org/abs/2610.38869)

## 内容

arXiv:2610.38869v1 Announce Type: new
Abstract: Large Language Models (LLMs) are increasingly being used as cognitive interfaces that shape how users interpret evidence, communicate, and make decisions. As deployed systems become more multimodal, tool-using, and multi-agent, safety failures no longer arise only from isolated harmful outputs, but also from how agents update, store, and propagate epistemic commitments across retrieval, memory, tools, and peer communication. In this paper, we define belief as an engineering abstraction for evidence-based commitments that guide downstream action. Building on this view, we propose the Explicit Belief Multi-Agent System (EB-MAS), which externalizes belief states into a structured substrate, uses belief operators to propose candidate updates, and applies a Cognitive Firewall to bound or reject updates that are weakly evidenced but strongly driven by vulnerability cues. We also discuss the risk of group belief at the group level, including manufactured consensus, collusion, and cascading misinformation, and outline practical integration challenges around grounding, false positives, scalability, and ethical misuse. Therefore, scalable agent safety requires not only better output filtering or stronger base models, but also explicit interfaces for tracing, calibrating, and constraining belief revision at runtime.
