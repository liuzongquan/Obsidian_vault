---
title: "TAPES: Task-Aligned Joint Predictive Pretraining for Transaction Event Sequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04747"
tags: ["TAPES", "交易序列", "预训练"]
---

# TAPES: Task-Aligned Joint Predictive Pretraining for Transaction Event Sequences

按下游效用选择预测目标集并做联合似然预训练，在交易风险与金融基准上优于代表性基线。

[阅读原文](https://arxiv.org/abs/2611.04747)

## 内容

arXiv:2611.04747v1 Announce Type: cross
Abstract: Transaction event sequences support diverse prediction tasks in online commerce and digital financial services. The same transaction records can yield prediction targets with different semantics, including values, changes, and relations to past events. These targets impose different constraints on history representations, but their predictability alone does not establish the downstream utility of a target set. Moreover, target-wise prediction losses do not explicitly model conditional co-occurrence among targets. To address these challenges, we propose TAPES, a task-aligned joint predictive pretraining framework for transaction sequences. TAPES constructs a finite collection of candidate target sets from admissible field-operator combinations. It selects a target set according to the downstream utility of representations learned through short joint pretraining trials under matched budgets. It then reinitializes the encoder and pretrains it on the selected targets through a joint likelihood parameterized by a shared discrete latent variable, before downstream supervised adaptation. Experiments in a real-world transaction-risk setting and on multiple public financial benchmarks spanning diverse downstream tasks demonstrate that TAPES outperforms representative baselines. Ablation studies further validate the contributions of predictive target selection and joint modeling.
