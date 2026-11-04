---
title: "TurnTurk-GPT: Text-Based Turn-Taking Prediction for Turkish"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42010"
tags: ["TurnTurk-GPT", "轮次预测", "土耳其语"]
---

# TurnTurk-GPT: Text-Based Turn-Taking Prediction for Turkish

提出土耳其语文本轮次预测模型TurnTurk-GPT，在真实对话上优于多语言端点检测器。

[阅读原文](https://arxiv.org/abs/2610.42010)

## 内容

arXiv:2610.42010v2 Announce Type: replace
Abstract: This paper presents TurnTurk-GPT, a text-based turn-taking predictor for Turkish obtained by fine-tuning a Turkish GPT-2 model with the TurnGPT objective on synthetic and real dialogue, and evaluates it on real Turkish conversation against rule baselines, a zero shot Turkish language model and a widely used multilingual end-of-turn detector. Evaluation uses word-level decision points on unpunctuated, lower-cased text approximating the output of streaming speech recognisers, recording-disjoint and speaker-disjoint folds, nested threshold selection and paired cluster bootstrap tests. TurnTurk-GPT outperforms the multilingual detector under both recording-disjoint and speaker-disjoint evaluation. Its gain over a zero-shot Turkish language model is largest for speakers seen in training, while on unseen speakers it matches this strong baseline. Removing the suffixes of the turn-final word reduces AP by up to 44%, against 2% for a sentence-internal word, locating the Turkish end-of-turn cue in verb-final morphology. Synthetic dialogue alone yields the weakest trained model, and when a speaker pauses the zero-shot and multilingual baselines remain close to chance. The model and the evaluation protocol are publicly released.
