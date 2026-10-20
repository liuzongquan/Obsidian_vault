---
title: "Re:Cognize -- A Framework For Open-Set Comic Character Re-Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.34032"
tags: ["Re:Cognize", "漫画角色再识别", "VOUCH"]
---

# Re:Cognize -- A Framework For Open-Set Comic Character Re-Identification

提出开放式漫画角色再识别框架Re:Cognize与记忆增强基线MECHA，并给出仅在证据充分时更新记忆的VOUCH策略。

[阅读原文](https://arxiv.org/abs/2609.34032)

## 内容

arXiv:2609.34032v2 Announce Type: replace
Abstract: Comics and manga tell stories through characters whose appearances change from panel to panel, yet readers recognise them hundreds of pages later without ever consulting a cast list. Character re-identification models rarely face the same challenge: existing evaluations give them a fixed set of identities before the story begins. \textbf{Re:Cognize} instead asks models to recognise characters as the story unfolds and learn who is who along the way. Across three manga corpora, we evaluate five Re-ID backbones and \textbf{MECHA}, a memory-augmented baseline we introduce, and find that the central difficulty lies somewhere unexpected. Recognising familiar characters is nearly solved. Knowing which matches to trust is not. When models build a gallery and grow it from their own predictions, their performance deteriorates, even though correct identity labels would improve it by over twenty points. This raises a simple question: when should a model trust its own match? We derive a single comparison that determines when gallery updates improve recognition and use it to design \textbf{VOUCH}, which updates its memory only when the page provides supporting evidence. Without fitting additional parameters, VOUCH recovers between one-third and two-thirds of the improvement available from perfect labels. RE:COGNIZE measures whether a model can recognise characters as it reads; VOUCH shows how to remember them reliably. We focus our methodological claims on identity maintenance for previously encountered characters, while separately evaluating new-character emergence as a diagnostic under a fixed reference rule to distinguish recognition from discovery.
