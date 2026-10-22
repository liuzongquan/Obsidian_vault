---
title: "Personalization Without Stereotyping: Do Speech LLMs Know When to Turn a Deaf Ear?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13550"
tags: ["BASIS-Bench", "语音LLM", "刻板印象"]
---

# Personalization Without Stereotyping: Do Speech LLMs Know When to Turn a Deaf Ear?

提出BASIS-Bench从人口鲁棒性、刻板偏差与个性化三方面评测语音LLM，发现多数模型无法正确实现个性化。

[阅读原文](https://arxiv.org/abs/2610.13550)

## 内容

arXiv:2610.13550v2 Announce Type: replace
Abstract: Recent speech LLMs can leverage rich paralinguistic cues, enabling more complex and personalized interactions. However, little work investigates how this sensitivity can lead to stereotyping, and existing evaluations largely measure demographic disparities without distinguishing beneficial personalization from stereotypical behavior. We introduce BASIS-Bench, a benchmark designed to disentangle these two aspects through three axes: (1) demographic robustness, measuring disparities in content-based tasks across speakers and demographic classification capabilities; (2) stereotypical bias, measuring whether perceived demographic cues trigger unprompted stereotypical behavior; and (3) personalization, measuring whether models can tailor responses to demographic characteristics when explicitly requested. We evaluate eight recent speech LLMs and find that, despite often recognizing demographic cues, most fail to translate them into appropriate personalization. Explicit demographic labels improve personalization but also amplify stereotypical associations already present in the textual backbones. These findings highlight the need to train speech LLMs not only to perceive demographic cues, but to learn when they should shape their responses.
