---
title: "GT-FENG: General Theory of Factual Evaluation and Normative Grounding in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18279"
tags: ["事实评估", "规范接地", "参考集"]
---

# GT-FENG: General Theory of Factual Evaluation and Normative Grounding in Language Models

提出GT-FENG评估依赖辖区与定义的事实正确性，发现错误归因随参考集扩大显著变化。

[阅读原文](https://arxiv.org/abs/2611.18279)

## 内容

arXiv:2611.18279v3 Announce Type: replace
Abstract: Whether a language model's answer is correct often depends on jurisdiction, time, and definition. A wrong answer may match several documented rules, so rule-based error attribution is ambiguous and depends on the evaluator's reference set. We introduce GT-FENG (General Theory of Factual Evaluation and Normative Grounding), a framework that evaluates contextual correctness, retains every matching rule under a stated source mapping, and reports how attribution changes across nested reference sets. We show that answer values alone cannot identify which source a model used when distinct sources share a value, and we propose the FENG value, a measure of rule matching corrected against nearby-value perturbations. In nine models' answers on Medicaid, the share of wrong answers attributed only to other states falls from 58.6% to 33.1% as the reference set grows, and 10.3 of these 25.5 percentage points exceed the drop observed when answers are shuffled across states; unemployment insurance and 11 models' released answers on FiscalQA Pro show the same dependence. We check the labels against planted sources of known origin and test the evaluator under a matched-settings rerun and on a Boolean version of the questions. We release gtfeng, an open-source Python package implementing the framework.
