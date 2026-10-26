---
title: "KrishokTech: A Bengali Agricultural Advisory System with Explicit Authorization Controls"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32817"
tags: ["孟加拉语", "农业问答", "授权控制"]
---

# KrishokTech: A Bengali Agricultural Advisory System with Explicit Authorization Controls

构建孟加拉语农业咨询系统KrishokTech，以授权边界控制高风险请求并减少跨作物检索违规。

[阅读原文](https://arxiv.org/abs/2610.32817)

## 内容

arXiv:2610.32817v1 Announce Type: new
Abstract: For agricultural advisory, generating an answer is only part of the problem: the system must also control unsafe requests, work with limited connectivity, and accommodate changing guidance. KRISHOKTECH is a Bengali agricultural advisory system built around an explicit authorization boundary around generation. Before retrieval, normalization and rule-based admission checks refer policy-covered high-risk requests and ask for a crop when treatment intent is underspecified. The system then binds retrieval to a single crop and asks for confirmation when the text and image indicate different crops. After generation, a narrow verifier removes dosage claims not supported by retrieved BARI/BRRI evidence. Agricultural guidance is kept in an external evidence index that can be updated without retraining the generator, while browser-side vision and local retrieval reduce connectivity requirements. The interface makes these decisions visible as ASK, CONFIRM, REFER, and DROP, together with their evidence. On 200 farmer queries and 400 stress queries, the controls halted underspecified requests and reduced cross-crop retrieval violations from 36.5% to 0% under the tested alias filter. Mismatch detection caught 453 of 454 text-image conflicts, while the verifier caught 114 of 118 inserted dosage errors. The demonstration shows how these controls govern the path from request to delivered advice.
