---
title: "Jailbreak susceptibility prediction and mitigation via the behavioral geometry of models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26409"
tags: ["越狱预测", "行为几何", "防御迁移"]
---

# Jailbreak susceptibility prediction and mitigation via the behavioral geometry of models

提出模型群体行为几何框架，用少量探测预测越狱易感性并以AUPRC 0.94检测，支持防御迁移。

[阅读原文](https://arxiv.org/abs/2605.26409)

## 内容

arXiv:2605.26409v2 Announce Type: replace-cross
Abstract: Evaluating and mitigating a generative system's susceptibility to jailbreak attacks is critical to its safe deployment. Given the number of deployable systems, full per-configuration evaluation and optimization is impractical. In this paper, we formalize the behavioral geometry of a population of models that, by leveraging previously evaluated and defended models, supports both efficient susceptibility prediction and effective defense transfer across a population. We apply the framework to 82 models spanning 24 providers and to 100 system configurations of a single base model. Simple methods that use the behavioral geometry reach an AUPRC of $0.94$ for susceptibility detection with $\approx98\%$ fewer probes relative to a full evaluation. Using the behavioral geometry to select which model to transfer an optimized defense from outperforms same-provider assignment ($+4.1\%$, $p = 0.004$) at no additional probe cost, with a set of three models sufficient to cover the population. Results are robust to hyperparameter selection and judge.
