---
title: "The Curse of Helpfulness: Inverse Scaling Law in Robustness to Distractor Instructions via DistractionIF"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.29491"
tags: ["DistractionIF", "逆缩放", "GRPO"]
---

# The Curse of Helpfulness: Inverse Scaling Law in Robustness to Distractor Instructions via DistractionIF

论文提出DistractionIF基准，发现模型越大对干扰指令越脆弱（最高掉30分），GRPO可提升15.5%鲁棒性。

[阅读原文](https://arxiv.org/abs/2605.29491)

## 内容

arXiv:2605.29491v3 Announce Type: replace
Abstract: Large Language Models (LLMs) are increasingly deployed in agentic and retrieval-augmented generation (RAG) systems, where they must execute user-specified tasks over externally provided reference text. In practice, such context is often unstructured and contaminated with benign but instruction-like semantic noise, such as editorial comments and system traces, which should be treated strictly as data. We introduce DistractionIF, a benchmark designed to evaluate robustness against such distractor instructions in reference text. Across a broad range of models, we observe a consistent inverse scaling phenomenon: larger models are often less robust, with performance dropping by up to 30 points as scale increases. Mechanistically, our perplexity analysis reveals that scaling erodes the probabilistic boundary between robust and distracted behaviors, making models increasingly prone to over-interpreting noise as instructions. To address this, we demonstrate that reinforcement learning, specifically Group Relative Policy Optimization (GRPO), can restore this boundary, improving robustness by up to 15.5% without compromising general instruction-following capability. Our findings highlight a critical instruction-following robustness gap in reference-grounded tasks and establish reinforcement learning as a promising path for enforcing strict data-instruction separation at scale.
