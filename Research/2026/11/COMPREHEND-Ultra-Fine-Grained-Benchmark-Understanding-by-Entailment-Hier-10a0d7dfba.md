---
title: "COMPREHEND: Ultra-Fine-Grained Benchmark Understanding by Entailment Hierarchy"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04249"
tags: ["COMPREHEND", "蕴含层级", "提示分类"]
---

# COMPREHEND: Ultra-Fine-Grained Benchmark Understanding by Entailment Hierarchy

用蕴含层级构建超细粒度提示分类体系，WildBench上蕴含/忠实度指标从22.6升至41.7。

[阅读原文](https://arxiv.org/abs/2611.04249)

## 内容

arXiv:2611.04249v1 Announce Type: new
Abstract: Understanding what kind of prompts users typically ask and how well an LLM performs on these prompt categories is crucial for LLM practitioners. The existing methods satisfy the demand by hierarchically clustering the user prompts and synthesizing the cluster names using an LLM to build a taxonomy. However, the cluster names from these methods are usually too general for humans to understand the detailed prompt distributions and identify the exact strengths and weaknesses of LLMs. In this study, we propose COMPREHEND, which automatically constructs an ultra-fine-grained entailment hierarchy for the prompts. The entailment hierarchy replaces the cluster names in the taxonomy with sentences to provide more precise cluster descriptions for more fine-grained categorization. Compared with EvalTree, a state-of-the-art taxonomy construction method, COMPREHEND improves an entailment/faithfulness metric from 22.6 to 41.7 and an informative metric from 16.3 to 39.1 in WildBench. Our experiments also show that the weakness report generated based on our entailment hierarchy is much more informative than EvalTree in terms of predicting the response scores in the benchmark. All the code is released in https://github.com/JackNapier20/COMPREHEND\_public.
