---
title: "In-Context Learning for Diagram Code Generation: What is the Effect on Faithfulness and Quality?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.20476"
tags: ["图代码生成", "上下文学习", "忠实度"]
---

# In-Context Learning for Diagram Code Generation: What is the Effect on Faithfulness and Quality?

比较零样本与两类ICL图代码生成，发现话语分析到图示例将上下文忠实度幻觉几率降低近70%。

[阅读原文](https://arxiv.org/abs/2601.20476)

## 内容

arXiv:2601.20476v3 Announce Type: replace
Abstract: We investigate how provision of in-context examples based on discourse similarity affects quality and hallucination in diagram code generation from educational materials. Using a sample of texts as sources for diagram generation, we test two methods using a conventional text-to-diagram task format, instruction-based zero-shot generation and ICL with text-to-diagram examples, and an unconventional ICL method with a discourse analysis-to-diagram example, which requires a model to generate a diagram from a discourse analysis. We evaluate AI-generated diagrams for faithfulness to provided context and their quality outcomes using both human and automated evaluation. Bayesian data analysis of the human diagram evaluation shows that there is significant evidence that the unconventional task format improves context faithfulness in diagram generation compared to the zero-shot instruction with reducing the odds of context faithfulness hallucination by nearly $70\%$; however, we do not find the ICL having a significant effect on the diagram aesthetic presentation and superficial coherence. Evaluation with the LLM-as-a-judge G-Eval metric shows nearly 4.5-fold increased odds of the perfect faithfulness outcome for the novel ICL task. Our study provides a novel insight into ICL format effect on superficial fluency and faithfulness in context-grounded structured diagram code generation.
