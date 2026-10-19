---
title: "Recognizing Atari and Assessing Sente: Controlled Evaluation Tasks for Language-Based Go Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22953"
tags: ["围棋Agent", "Atari", "术语识别"]
---

# Recognizing Atari and Assessing Sente: Controlled Evaluation Tasks for Language-Based Go Agents

论文构建围棋术语受控评测，发现LoGos难识别Atari关系变化及战略含义。

[阅读原文](https://arxiv.org/abs/2610.22953)

## 内容

arXiv:2610.22953v1 Announce Type: new
Abstract: Domain terminology provides concise descriptions of game states and strategic relationships, but whether game-playing language models can accurately recognize these concepts and relate them to move evaluation remains unclear. We construct a controlled evaluation set centered on atari and its relationship to sente in Go, examining terminology recognition under local board changes and move evaluation under different strategic conditions. We conduct our tests on LoGos, a Go language model, after fine-tuning it with terminology and commentary supervision. The model struggles to recognize changes in the atari relationship and assess its strategic implications. Its terminology predictions are associated with move preferences even when those preferences contradict the reference evaluation. Our controlled tests provide a framework for examining whether language-based Go agents connect domain terminology with precise board relationships and strategic move values.
