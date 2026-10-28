---
title: "Detect Before You Disambiguate: Perturbation-Based Input Ambiguity Detection in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36353"
tags: ["输入歧义检测", "保标签扰动", "不确定性"]
---

# Detect Before You Disambiguate: Perturbation-Based Input Ambiguity Detection in LLMs

提出保标签扰动框架检测LLM输入歧义，黑盒规则与白盒重要性引导两种检测器在四类数据集上优于基线。

[阅读原文](https://arxiv.org/abs/2610.36353)

## 内容

arXiv:2610.36353v1 Announce Type: new
Abstract: Large language models (LLMs) often answer ambiguous inputs as if they had a single intended meaning. This is problematic because input ambiguity is an upstream source of uncertainty: when a prompt admits multiple valid interpretations, the key question is whether the model should answer directly at all. Existing input uncertainty methods often rely on LLM-generated statements or clarifications, but such transformations may already disambiguate the input before the ambiguity is measured. We propose a label-preserving perturbation framework for input ambiguity detection in which perturbations remain close to the original input while preserving its label. We instantiate this principle with two detectors: a black-box rule-based perturbation library and a white-box importance-guided method using model-internal signals. Experiments across four datasets in open-domain, conversational, and visual QA show that our methods outperform output-side uncertainty baselines and LLM-paraphrase-based perturbation baselines. Our results highlight the importance of detecting ambiguity before attempting to disambiguate it. Our code is available \href{https://github.com/Xiao0o0o/input-ambiguity-detection}{\textcolor{purple}{here}}.
