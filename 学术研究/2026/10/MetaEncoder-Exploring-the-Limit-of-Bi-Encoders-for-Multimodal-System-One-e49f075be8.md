---
title: "MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11316"
tags: ["MetaEncoder", "双编码器", "多模态决策"]
---

# MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface

提出MetaEncoder将Muse-Glimmer 30B微调为自然语言决策编码器，在11个基准190项任务上评测。

[阅读原文](https://arxiv.org/abs/2610.11316)

## 内容

arXiv:2610.11316v1 Announce Type: cross
Abstract: System One models output constrained decisions and probability distributions rather than free-form text generation. While prevailing paradigms rely on structured schema objects to encode state, intent, and candidate choices, we revisit a fully natural language-based System One interface. In this framework, both the user request and each candidate option are expressed in natural language, supported by multimodal (image and video) auxiliary inputs. We introduce MetaEncoder, which fine-tunes a pre-trained Muse-Glimmer 30B decoder into an instruction-following decision-making encoder. To scale effectively across both small closed-set (< 256) and massive open-set (millions) candidate spaces, MetaEncoder employs a bi-encoder architecture trained via unidirectional contrastive learning for request-candidate alignment. We conduct extensive evaluations across 11 benchmark suites and 190 tasks spanning multimodal decision-making, understanding (closed-set) and retrieval (open-set), highlighting where MetaEncoder beats SOTA multimodal encoders, as well as its current limits on reasoning-intensive tasks.
