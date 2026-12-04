---
title: "A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05667"
tags: ["robots.txt", "蜜罐审计", "AI合规"]
---

# A Legion of Unruly Robots! A Honeypot Audit of Generative AI Chatbot Services' Compliance with robots.txt

对六个生成式AI聊天服务做120天蜜罐审计，发现撤回同意后已索引内容抓取几乎不变。

[阅读原文](https://arxiv.org/abs/2612.05667)

## 内容

arXiv:2612.05667v1 Announce Type: new
Abstract: Generative AI chatbot services increasingly answer user prompts by retrieving and synthesising web content, intensifying tensions over the bots that scour the open web. In the absence of other low-barrier technical solutions, the Robots Exclusion Protocol (robots.txt) remains the primary way for web publishers to grant or deny bots access to their content. This voluntary consent system is in crisis, yet prior evidence is largely observational, and to our knowledge no controlled audit of GenAI chatbot services' compliance exists. Moreover, providers now run separate pipelines for training data collection, search indexing, and prompt-time retrieval, so honouring a consent signal in one pipeline need not carry over to another. We ran a controlled honeypot audit of six chatbot services: we published 24 synthetic researcher profiles, each under one of four consent-signal settings, probed them daily through provider APIs for 120 days, and compared the responses with our server logs. Chatbot services do not all behave alike. Four of six providers largely honour consent signals present at publication, and when a restriction is lifted, several resume retrieval within days. One provider kept returning restricted content regardless. When consent is withdrawn, however, a case prior research has left unexplored, retrieval of already indexed content changes very little. Our server logs explain why: the agents that read the directive are often not the ones that fetch content to answer prompts. Consent can thus be given but not effectively withdrawn. We argue that this asymmetry matters for fairness and AI governance, as it places the burden of consent on content producers, who have the least technical leverage. We contribute a reusable honeypot method for auditing inference-time compliance.
