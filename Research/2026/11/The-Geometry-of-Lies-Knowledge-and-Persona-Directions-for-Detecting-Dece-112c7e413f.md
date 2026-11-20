---
title: "The Geometry of Lies: Knowledge and Persona Directions for Detecting Deception in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26545"
tags: ["谎言检测", "人格方向", "线性探针"]
---

# The Geometry of Lies: Knowledge and Persona Directions for Detecting Deception in Large Language Models

研究LLM说谎检测的知识方向与人格方向，在70B模型上评估跨类型谎言的迁移性。

[阅读原文](https://arxiv.org/abs/2611.26545)

## 内容

arXiv:2611.26545v1 Announce Type: new
Abstract: Linear probes are the cheapest LLM lie detectors but often fail to transfer across kinds of lie. Label-free directions from honest and deceptive role-play are untested at 70B scale and on lies about knowledge, where a lie and an honest denial can be identical. We widen a published persona bank with roles that deny knowledge they have, plus honest counterparts. At each model's middle layer the resulting persona direction ranks lies across Liars' Bench better than single-dataset probes on three of its four models; it fails on Qwen, even when Qwen stays in role far more often. On Llama-3.3-70B-Instruct it beats directions from a random persona bank, but its gain over the published direction is within the range of random widenings. On lies about knowledge, persona directions mainly track a reply's wording: where lies and honest denials share their words, our three main contrasts stay inside the random-direction band on Llama and Qwen and reach only its edge on Gemma, though on Mistral one clears it. A knowledge direction contrasts questions the model can answer with ones nobody can, each followed by the same scripted denial. It separates lies from identical honest denials on two models and narrowly on a third, but not on the fourth; its other results partly depend on the benchmark's wording. On the Gender-Secret fine-tune it clears the band by a few hundredths on Llama and fails on Mistral. The sum of the two directions ranks lies better than a supervised probe at the same depth on all four models (on one, both near chance) but is level with the persona direction on Llama's average and behind that probe on held-out lies. More varied role-play questions do not help the persona direction on Liars' Bench.
