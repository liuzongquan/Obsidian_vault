---
title: "ReCast: Attribution-Oriented Step Representation Learning for LLM-Based Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 79
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11334"
tags: ["ReCast", "失败归因", "步骤表示学习"]
---

# ReCast: Attribution-Oriented Step Representation Learning for LLM-Based Agent Systems

提出面向归因的步骤表示学习ReCast，在四个失败归因基准上取得最佳Hit@1。

[阅读原文](https://arxiv.org/abs/2610.11334)

## 内容

arXiv:2610.11334v1 Announce Type: new
Abstract: In LLM-based agent systems, failures can originate from early steps whose effects propagate through subsequent interactions, making their origins difficult to identify. To trace such failures back to their origin, failure attribution has been formulated as the task of identifying the earliest step responsible for the failure. Recent methods leverage LLM internal signals for failure attribution, typically using hidden states as step representations. We therefore conduct an empirical study to evaluate how effectively these representations distinguish root-cause steps from other steps and find limited separation. Motivated by this observation, we propose ReCast, a step representation learning method that transforms hidden states from a frozen LLM into attribution-oriented step representations. ReCast first selects attribution-relevant layers, then constructs complementary pattern and deviation features, and finally learns contextualized step representations through an encoder trained with contrastive and ranking objectives. We also introduce ReCast-2K, a training dataset for failure attribution. ReCast achieves the best Hit@1 across four benchmarks, surpassing the strongest baseline by 5.65 and 9.19 pp on Who&When Algorithm and Handcrafted, respectively. Code is available at https://anonymous.4open.science/r/ReCast-5FB6 .
