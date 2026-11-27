---
title: "The Open Proof Corpus: A Large-Scale Study of LLM-Generated Mathematical Proofs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.21621"
tags: ["Open Proof Corpus", "数学证明", "人工评估"]
---

# The Open Proof Corpus: A Large-Scale Study of LLM-Generated Mathematical Proofs

发布逾5000条人工评估的LLM数学证明数据集OPC，含USAMO与IMO正确解，用于分析自然语言与形式证明差距。

[阅读原文](https://arxiv.org/abs/2506.21621)

## 内容

arXiv:2506.21621v3 Announce Type: replace-cross
Abstract: In recent months, large language models (LLMs) have made significant progress in mathematical proof generation, but further advancement is hindered by the lack of a large-scale, high-quality dataset of human-evaluated proofs. While expensive to create, such a dataset is essential for driving improvements in training and enabling a rigorous analysis of proof generation capabilities. In this work, we present the Open Proof Corpus (OPC), a dataset comprising over 5,000 human-evaluated proofs produced by state-of-the-art LLMs. The OPC was specifically designed for broad applicability and downstream usage in proof generation research and is the first to include a substantial number of correct, LLM-generated solutions to problems from prestigious mathematics competitions such as the USAMO and IMO. Using the OPC, we explore critical questions in automated proof generation: (1) the performance gap between natural language and formal proof generation, (2) the discrepancy between final-answer accuracy and full-proof validity, and (3) the impact of best-of-n selection on proof quality. Finally, to showcase the utility of the OPC, we finetune an 8B-parameter model on the dataset, obtaining a model that performs on par with the best model, Gemini-2.5-Pro, on the task of evaluating proof correctness.
