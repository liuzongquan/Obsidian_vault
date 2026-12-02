---
title: "TraceFaith: Evaluating Behavioral Dependence on Multimodal Reasoning Traces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01762"
tags: ["多模态推理", "行为依赖", "忠实性评估"]
---

# TraceFaith: Evaluating Behavioral Dependence on Multimodal Reasoning Traces

提出TraceFaith编辑推理轨迹测试VLM行为依赖，语义编辑改变回答55.5%，释义仅0.9%。

[阅读原文](https://arxiv.org/abs/2612.01762)

## 内容

arXiv:2612.01762v1 Announce Type: new
Abstract: A vision-language model can explain a science answer by pointing to evidence in a diagram and stating how it supports the answer. The explanation may sound convincing, but reading it alone does not show how the model would respond if the stated reasoning changed. TraceFaith tests that response by separating visual and textual evidence, scientific principle, inference, and the claim linking the inference to an answer option. We edit specified fields, leave the others unchanged, and give the resulting trace to the same model in a separate run. Across four models and three multimodal science datasets, edits that change the meaning of the trace change the response in 55.5% of 14,064 matched comparisons, versus 0.9% for meaning-preserving paraphrases, a gap of 54.6 percentage points. Abstention accounts for most of this difference, but transitions to another answer option still exceed the paraphrase rate by 12.1 percentage points. In smaller experiments with two models, response changes persist when using the trace is optional. An LLM-as-a-judge misses 40.3% of the semantic edits that change a response in the primary analysis. These results characterize how models react to supplied reasoning, including when they abstain or select a designated distractor, rather than how they arrived at their original answers.
