---
title: "Revisiting data-driven dynamic security assessment with a tabular foundation model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.16031"
tags: ["表格基础模型", "电力系统", "动态安全评估"]
---

# Revisiting data-driven dynamic security assessment with a tabular foundation model

用表格基础模型做电力系统动态安全评估，仅需120个标注样本即达约90% Macro F1。

[阅读原文](https://arxiv.org/abs/2607.16031)

## 内容

arXiv:2607.16031v2 Announce Type: replace-cross
Abstract: Data-driven pre-fault dynamic security assessment (DSA) rapidly evaluates the dynamic risk of credible contingencies on a power system using machine learning (ML). Existing approaches face two limitations. First, they require a large labelled database for training, with a separate model trained, tuned, and maintained for each contingency in a potentially long list of credible contingencies. Second, the trained models generalize poorly to unseen contingencies. This work addresses these limitations by using a tabular foundation model (TFM) that assesses stability through in-context learning, and requires no retraining or hyperparameter optimization. We use a single TFM to assess many contingencies at once, removing the need to train one classifier per contingency. We also characterize when using electrical distance coordinates (EDC) as continuous features enables the TFM to generalize to unseen contingencies and when it does not, showing how a few labelled samples can reliably improve generalization. Through comprehensive case studies on the IEEE 68-bus system, we show that a single TFM attains an average Macro F1 score of about 90\% with only 120 labelled samples per contingency, outperforming both classical ML and deep learning baselines, without any model retraining or hyperparameter tuning. For held-out contingencies, we show that using just 10 labelled samples of the new contingency with a modified EDC encoding matches the balanced accuracy of the best achievable transfer learning oracle model, which requires fully labelled data and is not deployable in practice. Overall, this initial study paves the way for developing and deploying foundation models for power system operations, with possible applications across multiple operational tasks.
