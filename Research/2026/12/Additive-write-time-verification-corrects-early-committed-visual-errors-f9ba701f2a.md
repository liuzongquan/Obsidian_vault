---
title: "Additive write-time verification corrects early-committed visual errors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04227"
tags: ["写时验证", "视觉语言模型", "错误级联"]
---

# Additive write-time verification corrects early-committed visual errors

提出写时状态验证，在解码中由外部验证器纠正早期错误，9个VLM计数得分最高提升20.7个百分点。

[阅读原文](https://arxiv.org/abs/2612.04227)

## 内容

arXiv:2612.04227v1 Announce Type: new
Abstract: An early mistake during decoding can become a premise for later predictions. Subsequent clauses or turns then stay consistent with that mistake even when the source image or text remains in view, so editing finished text leaves dependent spans corrupted. Here we test how commitment timing shapes error cascades and introduce write-time state verification for diffusion and autoregressive models. Controlled interventions show that early wrong claims cause larger downstream errors than late ones, and initial count errors persist across multi-turn dialogues. As words form during decoding, an online monitor flags checkable claims. External verifiers score candidate values and combine them with the generator's commit-step distribution to update the active state before dependent text forms. Across nine 7B-32B vision-language models, write-time verification raises mean count scores by up to 20.7 percentage points. The same systems prevent multi-turn error propagation and extend to text reasoning and constrained generation.
