---
title: "Knowing When the Evidence Is Enough: Requirement-Directed Search with Horn-Closure Certificates"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34684"
tags: ["Certify", "Horn闭包", "证据充分性"]
---

# Knowing When the Evidence Is Enough: Requirement-Directed Search with Horn-Closure Certificates

Certify用需求超图与Horn闭包证书判定证据是否足够，答案正确率80%对57%。

[阅读原文](https://arxiv.org/abs/2610.34684)

## 内容

arXiv:2610.34684v1 Announce Type: cross
Abstract: After each Web search, a search-augmented model must decide whether its evidence suffices: answer, search again, or abstain. Prevailing systems leave this to holistic model judgement, which can accept a context naming every entity yet lacking one required fact. We instead make sufficiency structural: a per-query requirement hypergraph states which facts jointly yield another fact. This raises two challenges: deriving requirements from the question alone, and linking each requirement to passages about the right entity. Certify therefore decomposes the question, searches per requirement, and accepts links only after entity checks. Horn closure over the links yields a certificate, the minimal sufficient passages and their derivation, or an abstention naming open requirements. Given correct retrieval, requirements and links, the decision is sound, and complete up to the entity check. Pooled over three corpora with unanswerable twins, Certify decides significantly more accurately than search agents, graph retrieval and sufficiency judges in default configurations. On the same evidence, it matches a proprietary model's sufficiency label without an additional model call. Over 21M Wikipedia passages, entity checks add 4 to 13 points of decision accuracy where gold evidence exists. Finally, answers from its certificate are 80% correct, against 57% from all retrieved passages.
