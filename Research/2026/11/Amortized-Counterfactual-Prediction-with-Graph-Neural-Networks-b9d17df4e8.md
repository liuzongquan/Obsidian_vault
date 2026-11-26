---
title: "Amortized Counterfactual Prediction with Graph Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.13724"
tags: ["CFGNP", "反事实推断", "图神经网络"]
---

# Amortized Counterfactual Prediction with Graph Neural Networks

提出CFGNP端到端从观测数据直接回答反事实查询，无需估计因果图，MSE较基线低1.6-7倍。

[阅读原文](https://arxiv.org/abs/2610.13724)

## 内容

arXiv:2610.13724v2 Announce Type: replace-cross
Abstract: Counterfactual inference asks how an observed outcome might have differed under different circumstances, such as whether a patient would have recovered had they received a different treatment. Such questions arise whenever decisions depend on the outcomes of alternatives that were not observed. Answering counterfactual queries generally requires knowledge of the underlying causal structure, which is often unavailable in practice. A common approach is therefore to first estimate the causal graph from observational data and then perform counterfactual inference. However, errors in the estimated causal graph can propagate to downstream counterfactual predictions. To address this challenge, we introduce the Counterfactual Graph Neural Process (CFGNP), an end-to-end approach that answers counterfactual queries directly from observational data without first estimating a causal graph. CFGNP uses Graph Neural Networks (GNNs) to exploit the dual-graph structure by restricting cross-world message passing to corresponding factual--counterfactual variables. CFGNP both offers an approach that does not require knowledge of the causal graph and achieves stronger predictive performance than existing approaches. When trained on counterfactual pairs from the same structural causal model used for testing, CFGNP achieves $1.6-7 \times$ lower MSE than baselines that receive the true causal graph and the same counterfactual supervision, across seven benchmark variants. Furthermore, on synthetic causal graphs, a model trained only on 10-node graphs maintains strong predictive performance on graphs with up to 30 nodes, without retraining.
