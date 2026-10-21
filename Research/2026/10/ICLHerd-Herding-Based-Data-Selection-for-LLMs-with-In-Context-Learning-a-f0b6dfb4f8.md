---
title: "ICLHerd: Herding-Based Data Selection for LLMs with In-Context Learning as a Proxy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27142"
tags: ["ICLHerd", "数据选择", "vMF核"]
---

# ICLHerd: Herding-Based Data Selection for LLMs with In-Context Learning as a Proxy

提出ICLHerd，用von Mises-Fisher核平衡模式寻求与平均，并用ICL作验证代理选择LLM训练数据。

[阅读原文](https://arxiv.org/abs/2610.27142)

## 内容

arXiv:2610.27142v1 Announce Type: cross
Abstract: Data selection plays a central role in modern large language model training, as the quality of training data strongly influences downstream performance. A common approach is to curate a development set that encodes the desired skills (e.g., reasoning or multilinguality) and select data that are similar to them. Existing methods compute similarity using cosine distance over either the model's hidden states or gradients. However, we observe that this max-similarity strategy induces a mode-seeking bias: the selected data clusters tightly around the development samples. To address this, we propose ICLHerd, a data selection framework that leverages the von Mises-Fisher kernel to balance mode-seeking with mode-averaging. We further introduce in-context learning as a validation proxy, enabling efficient hyperparameter search over the balance trade-off. Results show that ICLHerd outperforms existing LLM data selection algorithms, highlighting the importance of balancing mode-seeking and mode-averaging.
