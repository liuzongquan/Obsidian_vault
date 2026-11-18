---
title: "RICE-PO: Turning Retrieval Interactions into Credit Signals for Reasoning Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26352"
tags: ["RICE-PO", "检索Agent", "信用分配"]
---

# RICE-PO: Turning Retrieval Interactions into Credit Signals for Reasoning Agents

提出RICE-PO把检索交互转为局部信用信号，在BRIGHT与BEIR上优于提示式Agent与组级RL基线。

[阅读原文](https://arxiv.org/abs/2605.26352)

## 内容

arXiv:2605.26352v4 Announce Type: replace
Abstract: Retrieval is increasingly moving from one-shot matching toward interactive reasoning, where language agents iteratively inspect evidence, reformulate queries, and search again. Training such agents raises a credit-assignment challenge: executable actions such as queries or summaries can be directly evaluated by the retriever, while latent reasoning steps are not directly observable and only affect future executable actions. This asymmetry makes outcome-level reward assignment unreliable, as the same final reward may credit reasoning steps that did not actually shape retrieval success. We propose RICE-PO, a critic-free policy optimization framework that converts retrieval interactions into localized learning signals. RICE-PO selects high-uncertainty executable actions as anchors, evaluates local counterfactual branches using retrieval metrics, and propagates credit to latent reasoning steps only when reasoning-to-action influence is strong and future residual effects are stable. On BRIGHT and BEIR, RICE-PO consistently outperforms prompt-based agents and group-based RL baselines under the same retriever setting. These results show that the structure of agent-environment interaction itself can provide useful supervision for training reasoning-based retrieval agents.
