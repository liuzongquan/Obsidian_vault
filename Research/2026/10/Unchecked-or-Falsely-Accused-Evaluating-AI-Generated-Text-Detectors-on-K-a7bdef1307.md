---
title: "Unchecked or Falsely Accused? Evaluating AI-Generated Text Detectors on Kazakh"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15870"
tags: ["AI文本检测", "哈萨克语", "误判率"]
---

# Unchecked or Falsely Accused? Evaluating AI-Generated Text Detectors on Kazakh

发布哈萨克语数据集AINA-KK，公开AI文本检测器误判高达81.4%人类文本。

[阅读原文](https://arxiv.org/abs/2610.15870)

## 内容

arXiv:2610.15870v1 Announce Type: new
Abstract: AI-text detectors are already applied to Kazakh writing, yet no study reports how often publicly available detectors flag Kazakh text whose human authorship is dated before ChatGPT. We present AINA-KK: 3,811 human passages from encyclopedic, news, web and educational pages that provably existed before ChatGPT, and 5,597 machine and gray-zone passages from 9 generators, including the Kazakh-built KazLLM and Sherkala, with script and length stress tests. Five English-trained detectors from the Hugging Face Hub flag up to 81.4% of human passages and 79.6% of published student essays; recalibrated, they catch at most 1.3% of machine text. Calibrated zero-shot detectors catch at most 50.3% of machine text from in-distribution generators. Fine-tuned encoders rank text almost perfectly, but mDeBERTa at its default threshold flags 24.4% of 50-word human excerpts, partly because machine outputs are shorter than human text; calibrated, it catches only 47.1% of KazLLM and 62.7% of Sherkala passages. Without script handling, machine-transliterated Latin-2021 text defeats every detector. Fixes that need no new data (calibration, script canonicalization, script-augmented and length-matched training, and an OR with a zero-shot scorer) form AINA-KK-Det. On test it flags 0.9% of human passages (95% CI 0.4-2.7; 1.5% on development data) and catches 85.2% of machine text from known generators, 92.9% from two unseen Gemini-family Gemma-4 models and 61.3% from the Kazakh-built ones; its configuration was chosen with test results in view. We release the data, code and detector at https://github.com/ozxmn/aina-kk.
