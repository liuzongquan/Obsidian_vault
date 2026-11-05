---
title: "Replicability, Reproducibility, and Robustness in Political and Social Science Research with Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06639"
tags: ["可复现性", "LLM测量", "堆叠集成"]
---

# Replicability, Reproducibility, and Robustness in Political and Social Science Research with Large Language Models

讨论LLM社会科学研究的可重复性与稳健性，提出概率标准和开放权重模型堆叠集成。

[阅读原文](https://arxiv.org/abs/2611.06639)

## 内容

arXiv:2611.06639v1 Announce Type: new
Abstract: This chapter addresses the central reproducibility problem of research with large language models. LLM output is probabilistic and varies across models and versions, which can have significant effects on downstream statistical results. The chapter distinguishes between replicability, reproducibility, and robustness, and proposes a probabilistic standard based on the distribution of results, not identical outputs. It introduces a standardized prompt script, tests within-model variation for encoders and decoders, and develops error-structure analysis to diagnose where models err and whether their errors align. Using three datasets, the chapter shows that measurement choice can reverse the sign of downstream regression coefficients. Existing design-based corrections with gold-labeled subsamples restore validity, but come at the cost of estimate precision. The main contribution of the chapter is a stacked ensemble of open-weight models that improves precision in the correction step while retaining estimate validity.
