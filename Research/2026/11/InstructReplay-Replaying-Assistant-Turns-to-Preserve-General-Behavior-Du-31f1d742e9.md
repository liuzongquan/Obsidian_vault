---
title: "InstructReplay: Replaying Assistant Turns to Preserve General Behavior During Factual Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32918"
tags: ["InstructReplay", "事实微调", "灾难遗忘"]
---

# InstructReplay: Replaying Assistant Turns to Preserve General Behavior During Factual Fine-Tuning

提出InstructReplay，在事实微调时回放模型自身对通用指令的回答，把五个通用基准平均跌幅从28.1分降到2.4分。

[阅读原文](https://arxiv.org/abs/2611.32918)

## 内容

arXiv:2611.32918v1 Announce Type: new
Abstract: Fine-tuning an instruction-tuned language model on new facts often erodes its general abilities. We find that standard fine-tuning lowers instruction-following, reasoning and coding benchmarks by 35 points on average, and that these losses track a collapse in answer length: fine-tuned models at least halve their responses, and the further a response drifts from the initial model's length, the more often it fails. We propose InstructReplay: the initial model answers a set of general instructions once, and during fine-tuning the model is kept close to the initial model on these answers. Across three model families and two domains, InstructReplay reduces the average decline on five general benchmarks from 28.1 to 2.4 points and keeps answer length close to the initial model's, while learning the new facts as well as standard fine-tuning. It balances learning and retention better than seven adaptation methods in all six settings. Controlled comparisons attribute the gain to replaying the model's own answers to general instructions rather than to the form of the loss.
