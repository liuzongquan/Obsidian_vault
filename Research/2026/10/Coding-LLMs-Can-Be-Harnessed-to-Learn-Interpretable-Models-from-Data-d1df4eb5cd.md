---
title: "Coding LLMs Can Be Harnessed to Learn Interpretable Models from Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14006"
tags: ["可解释模型", "规则学习", "编码智能体"]
---

# Coding LLMs Can Be Harnessed to Learn Interpretable Models from Data

提出简单harness反复提示编码LLM逐条生成规则，在表格数据尤其是小训练集上优于最先进规则学习器，并在文本任务上大幅领先。

[阅读原文](https://arxiv.org/abs/2610.14006)

## 内容

arXiv:2610.14006v1 Announce Type: cross
Abstract: Since compact, interpretable classifiers correspond to simple programs, it is natural to ask if LLM-based coding agents can be used to learn interpretable models from data. In this paper we present a simple harness that repeatedly prompts a coding LLM to produce the next rule in a rule set, given a sample of labeled examples. We show that this approach is competitive with, and often superior to, state-of-the-art rule-learning methods on tabular data, especially with small training sets, and wins by large margins on text, including against another LLM-based rule learner; that this approach outperforms standard harnesses, and that the approach immediately leads to new kinds of interpretable models, since coding agents are not restricted to search a highly restricted hypothesis space. In addition to the advances made in learning interpretable models, these results are of interest because they introduce a new class of coding benchmarks - construction of interpretable classifiers - which includes quantitative measurements of output quality (i.e., test-set error) and existing mature ``specialist coding algorithms'' (i.e., existing learning methods).
