---
title: "TurnTurk-GPT: Text-Based Turn-Taking Prediction for Turkish"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42010"
tags: ["TurnTurk", "土耳其语", "话轮预测"]
---

# TurnTurk-GPT: Text-Based Turn-Taking Prediction for Turkish

发布TurnTurk-GPT，用TurnGPT目标微调土耳其语GPT-2做文本话轮预测，在录音/说话人分离评估中优于多语种检测器。

[阅读原文](https://arxiv.org/abs/2610.42010)

## 内容

arXiv:2610.42010v1 Announce Type: new
Abstract: This paper presents TurnTurk-GPT, a text-based turn-taking predictor for Turkish obtained by fine-tuning a Turkish GPT-2 model with the TurnGPT objective on synthetic and real dialogue, and evaluates it on real Turkish conversation against rule baselines, a zero-shot Turkish language model and a widely used multilingual end-of-turn detector. Evaluation uses word-level decision points on unpunctuated, lower-cased text approximating the output of streaming speech recognisers, recording-disjoint and speaker-disjoint folds, nested threshold selection and paired cluster bootstrap tests. TurnTurk-GPT outperforms the multilingual detector under both recording-disjoint and speaker-disjoint evaluation. It outperforms the zero-shot language model only when the test speakers occur in training; on unseen speakers the two are statistically indistinguishable. Removing the suffixes of the turn-final word reduces AP by up to 44%, against 2% for a sentence-internal word, locating the Turkish end-of-turn cue in verb-final morphology. Synthetic dialogue alone yields the weakest trained model, and when a speaker pauses the zero-shot and multilingual baselines remain close to chance. The model and the evaluation protocol are publicly released.
