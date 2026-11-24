---
title: "Token Noise and the Illusion of Preference: A Shapley Value Framework for Auditing LLM-Simulated Choice Experiments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2404.01332"
tags: ["Token噪声", "Shapley值", "选择实验"]
---

# Token Noise and the Illusion of Preference: A Shapley Value Framework for Auditing LLM-Simulated Choice Experiments

提出基于Shapley值的审计方法，量化提示词token与格式变化对LLM模拟选择实验的影响。

[阅读原文](https://arxiv.org/abs/2404.01332)

## 内容

arXiv:2404.01332v4 Announce Type: replace-cross
Abstract: Large language models are increasingly used to simulate human respondents in choice experiments, yet their answers depend on the exact tokens of a prompt rather than on the offered products alone. I show that invisible characters, blank lines, or minor wording changes shift or reverse simulated choice probabilities. This sensitivity, which I term token noise, creates an illusion of preference and exposes studies to prompt hacking. I introduce a Shapley value audit that divides a model's choice response among the pieces of its prompt and reads each share beside the effect of removing that piece. The edit game divides the effect of several wording and formatting changes beside an actual price change. The word game divides a prompt's response across its words or tokens and summarizes the credit earned by the product attributes as the attribute share. Across four open-weight models and three product categories, wording and formatting edits could rival a substantive price change, while product attributes consistently received a minority of the word-level credit, sometimes less than the answer instruction. Framing cues could take credit from the very price they emphasized and frequently vanished or reversed across equivalent wordings of the question. A persona (even a bare statement that the respondent is a consumer) also shifted choice probabilities and the attributes' credit. Declared with its "players," reference, scale, and uncertainty, my audit separates what a simulated respondent prefers from how the question was asked, the distinction a study must draw before it reads a simulated choice as a preference.
