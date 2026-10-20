---
title: "Brittlebench: Quantifying LLM robustness via prompt sensitivity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.13285"
tags: ["Brittlebench", "提示敏感性", "模型鲁棒性"]
---

# Brittlebench: Quantifying LLM robustness via prompt sensitivity

提出Brittlebench量化模型对语义保持扰动的敏感性，扰动可使性能下降达12%并改变模型排名。

[阅读原文](https://arxiv.org/abs/2603.13285)

## 内容

arXiv:2603.13285v3 Announce Type: replace-cross
Abstract: Existing evaluation methods largely rely on clean, static benchmarks, which can overestimate true model performance by failing to capture the noise and variability inherent in real-world user inputs. This is especially true for language models, which can face human-generated text queries containing mistakes, typos, or alternative ways of phrasing the same question. In this work, we introduce a theoretical framework for quantifying model sensitivity to prompt variants, or brittleness, that can enable us to disentangle data-induced difficulty from prompt-related variability. Using this framework, we design a novel evaluation pipeline, Brittlebench, to holistically evaluate the sensitivity of frontier models. We apply semantics-preserving perturbations to a suite of popular benchmarks, and observe model performance to degrade as much as 12%. However, these perturbations do not affect all models equally: even a single perturbation alters the relative ranking of models in 63% of cases, impacting conclusions about comparative model performance. Decomposing the total variance of both state-of-the-art open-weight and commercial models, we find that semantics-preserving input perturbations can account for up to half of the performance variance for a given model. Brittlebench highlights the need for more robust evaluations and models, and allows us to systematically understand model brittleness.
