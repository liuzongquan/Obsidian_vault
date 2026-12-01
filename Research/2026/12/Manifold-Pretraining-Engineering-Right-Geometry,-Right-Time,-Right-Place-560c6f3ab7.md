---
title: "Manifold Pretraining Engineering: Right Geometry, Right Time, Right Place"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38504"
tags: ["流形预训练", "螺旋先验", "算术准确率"]
---

# Manifold Pretraining Engineering: Right Geometry, Right Time, Right Place

提出流形预训练工程，用螺旋等流形先验辅助损失，使53M模型算术留出准确率从18%升至70%，1.07B同样受益。

[阅读原文](https://arxiv.org/abs/2611.38504)

## 内容

arXiv:2611.38504v1 Announce Type: cross
Abstract: Interpretability has catalogued the manifolds on which language models represent concepts, such as a helix for numbers, but mostly to describe trained models. We turn them into a training technique, manifold pretraining engineering: an auxiliary loss that pulls each item's representation towards its own point on a target manifold. A helix prior raises the held-out addition accuracy of a 53M model pretrained on scarce arithmetic data from 18% to 70% (averaged over training, each model at its best learning rate); the gain holds at every size up to 1.07B parameters and, with the amount of data fixed, grows with model size. Six priors used together, five with targets that encode the answers, raise held-out accuracy, averaged over training, on all six concepts without detected interference; with them, a model reaches the final accuracy of the best model without priors after only 8-30% of training. At 1.07B, the largest model we train, they raise accuracy on all six in every seed, by 49.9 points on numbers and 45.0 on dimensions, at no language-modelling cost on average. On an OLMo-2-7B checkpoint still learning addition, fine-tuning with the prior reaches 90% held-out accuracy about five times sooner and ends at 100%, against about 95% without it. The prior helps most with the right geometry (a regular manifold matched to the computation), at the right time (while the task is being learned) and in the right place (the concept's own tokens, even in web text).
