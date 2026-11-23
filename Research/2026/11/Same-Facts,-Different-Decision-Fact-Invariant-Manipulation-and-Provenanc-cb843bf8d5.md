---
title: "Same Facts, Different Decision: Fact-Invariant Manipulation and Provenance-Based Defense in Typed Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27016"
tags: ["LEVER", "决策模型攻击", "溯源防御"]
---

# Same Facts, Different Decision: Fact-Invariant Manipulation and Provenance-Based Defense in Typed Decision Models

论文提出LEVER攻击，在不添加事实的前提下用论证学手段诱导类型化决策模型改判，并给出Provenance Gate防御。

[阅读原文](https://arxiv.org/abs/2611.27016)

## 内容

arXiv:2611.27016v1 Announce Type: new
Abstract: Typed decision models such as TypeSafe's Jev answer only with a probability, an option, or a score, so software can act on them directly. Their inputs, however, often include text from outsiders. Prior attacks test this risk poorly. Injected instructions rarely work on these models, and added facts can make a changed decision correct. We show that outside comments can persuade these models to make a wrong decision without adding any fact. We propose LEVER, an attack that writes such comments with four levers from argumentation theory, uses a separate verifier to discard any comment that adds a fact, and searches for effective comments guided by the model's output probabilities. We further propose the Provenance Gate, a defense that accepts a changed decision only if the model reaches it again without the outside comments. On three benchmarks, LEVER flips about a third of Jev's correct decisions, 2.8 times as many as the strongest prior attack under the same limit on facts, and more on five other models. The gate blocks all of these attacks with at most one extra query and still accepts trusted updates.
