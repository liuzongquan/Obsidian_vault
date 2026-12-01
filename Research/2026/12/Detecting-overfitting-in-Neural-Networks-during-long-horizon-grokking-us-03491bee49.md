---
title: "Detecting overfitting in Neural Networks during long-horizon grokking using Random Matrix Theory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.12394"
tags: ["随机矩阵理论", "过拟合检测", "grokking"]
---

# Detecting overfitting in Neural Networks during long-horizon grokking using Random Matrix Theory

用随机矩阵理论提出无需训练/测试数据即可检测过拟合的方法，识别长程grokking中的Correlation Traps。

[阅读原文](https://arxiv.org/abs/2605.12394)

## 内容

arXiv:2605.12394v3 Announce Type: replace-cross
Abstract: Training Neural Networks (NNs) without overfitting is difficult; detecting that overfitting is difficult as well. We present a novel Random Matrix Theory method that detects the onset of overfitting in deep learning models without access to train or test data. For each model layer, we randomize each weight matrix element-wise, $\mathbf{W} \to \mathbf{W}^{\mathrm{rand}}$, fit the randomized empirical spectral distribution with a Marchenko-Pastur distribution, and identify large outliers that violate self-averaging. We call these outliers Correlation Traps. During the onset of overfitting, which we call the "anti-grokking" phase in long-horizon grokking, Correlation Traps form and grow in number and scale as test accuracy decreases while train accuracy remains high. Traps may be benign or may harm generalization; we provide an empirical approach to distinguish between them by passing random data through the trained model and evaluating the JS divergence of output logits. Our findings show that anti-grokking is an additional grokking phase with high train accuracy and decreasing test accuracy, structurally distinct from pre-grokking through its Correlation Traps. More broadly, we find that some foundation-scale LLMs exhibit the same Correlation Traps, indicating potentially harmful overfitting.
