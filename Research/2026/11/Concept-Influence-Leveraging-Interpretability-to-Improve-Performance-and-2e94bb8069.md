---
title: "Concept Influence: Leveraging Interpretability to Improve Performance and Efficiency in Training Data Attribution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.14869"
tags: ["Concept Influence", "训练数据归因", "可解释性"]
---

# Concept Influence: Leveraging Interpretability to Improve Performance and Efficiency in Training Data Attribution

提出把模型行为归因到语义方向的Concept Influence，并给出一阶近似探针方法，快一个数量级以上。

[阅读原文](https://arxiv.org/abs/2602.14869)

## 内容

arXiv:2602.14869v2 Announce Type: replace
Abstract: As large language models are increasingly trained and fine-tuned, practitioners need methods to identify which training data drive specific behaviors, particularly unintended ones. Training Data Attribution (TDA) methods address this by estimating datapoint influence. Existing approaches like influence functions are both computationally expensive and attribute based on single test examples, which can bias results toward syntactic rather than semantic similarity. To address these issues of scalability and influence to abstract behavior, we leverage interpretable structures within the model during the attribution. First, we introduce Concept Influence which attribute model behavior to semantic directions (such as linear probes or sparse autoencoder features) rather than individual test examples. Second, we show that simple probe-based attribution methods are first-order approximations of Concept Influence that achieve comparable performance while being over an order-of-magnitude faster. We empirically validate Concept Influence and approximations across emergent misalignment benchmarks and real post-training datasets, and demonstrate they achieve comparable performance to classical influence functions while being substantially more scalable. More broadly, we show that incorporating interpretable structure within traditional TDA pipelines can enable more scalable, explainable, and better control of model behavior through data.
