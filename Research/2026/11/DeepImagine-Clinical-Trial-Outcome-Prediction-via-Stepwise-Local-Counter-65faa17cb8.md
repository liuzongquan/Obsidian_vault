---
title: "DeepImagine: Clinical Trial Outcome Prediction via Stepwise Local Counterfactual Imaginations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.23054"
tags: ["DeepImagine", "临床试验", "反事实推理"]
---

# DeepImagine: Clinical Trial Outcome Prediction via Stepwise Local Counterfactual Imaginations

提出DeepImagine逐步局部反事实想象，用LLM预测临床试验结果并优于一步预测。

[阅读原文](https://arxiv.org/abs/2604.23054)

## 内容

arXiv:2604.23054v3 Announce Type: replace-cross
Abstract: Predicting the outcomes of prospective clinical trials remains a major challenge. Clinical trial outcomes result from complex interactions among experimental factors such as drug interventions, participant demographics, and protocols. Here, we introduce DeepImagine, a framework that predicts target trial outcomes through stepwise counterfactual imagination anchored on historical trials with observed results. Starting from a relevant historical trial, DeepImagine sequentially modifies one differing experimental factor at a time. With each step a large language model (LLM) is posed a local counterfactual: how would the current imagined outcome change with this single perturbation? The updated result is carried forward as the input to the next step, until the historical configuration matches the target more closely, yielding the final prediction. Empirically, DeepImagine consistently outperforms traditional clinical trial outcome prediction methods and direct one-step prediction across several off-the-shelf LLMs, with further gains when multiple imagination pathways, initiated from different historical anchors, are aggregated. We also construct natural counterfactuals augmented with synthetic reasoning traces and train a family of specialized language models, each dedicated to learning one factor's local counterfactual transition. Integrating these learned local operators into DeepImagine yields substantial improvements over general-purpose LLM baselines. Our findings position stepwise counterfactual imagination, distinct from both correlational prediction and explicit structural causal modeling, as a promising direction for clinical trial outcome prediction. All code, training scripts, and evaluation scripts are available at \href{https://github.com/deepimagine-counterfactual/DeepImagine}{https://github.com/deepimagine-counterfactual/DeepImagine}.
