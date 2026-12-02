---
title: "The Silent Brush: Evaluating Artistic Style Leakage in AI Art Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17500"
tags: ["ArtArena", "风格泄漏", "AI艺术生成"]
---

# The Silent Brush: Evaluating Artistic Style Leakage in AI Art Generation

提出ArtArena协议审计文生图模型的隐性艺术风格泄漏，并在三个模型上验证。

[阅读原文](https://arxiv.org/abs/2605.17500)

## 内容

arXiv:2605.17500v2 Announce Type: replace-cross
Abstract: Text-to-image models are trained on web-scale data that include copyrighted and stylistically distinctive artworks, raising concerns about ownership, attribution, and unintended reuse. These models can learn stylistic patterns and reproduce them without any reference in the prompt, a phenomenon we term The Silent Brush. The risk is concrete for artists who personalize these models on their own artworks for co-creation and exploration. They personalize the base model rather than replacing it, so artworks strongly encoded in the base model can resurface in generations meant to carry the artist's style. Existing evaluations focus on near-duplicate retrieval or membership inference and miss this unrequested resurfacing. We introduce ArtArena, a model-agnostic protocol for auditing style leakage, built on four guiding principles: whether models imitate artworks, how they blend imitated artworks, whether these artworks exhibit proactive blending, and whether its strength can be steered. We validate ArtArena on SD v1.5, SDXL and SANA-1.5 through controlled interventions whose effects are known a priori, testing whether it recovers them. Furthermore, we demonstrate ArtArena as a practical audit for artists. We first identify the canonical artworks with the highest leakage potential for the base model. We then determine which of the canonical artworks are most likely to leak into generations meant to reflect the artist's style after personalization. We present a case study with two contemporary artists, Trent Anthony Francis and Gwenn Seemel. Each audit across the three models is summarized in an artist-facing leakage card.
