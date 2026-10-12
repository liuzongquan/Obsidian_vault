---
title: "Calibration in One Go: Jointly Learning Accurate and Calibrated Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13693"
tags: ["校准", "双层优化", "神经网络"]
---

# Calibration in One Go: Jointly Learning Accurate and Calibrated Neural Networks

提出用Stackelberg双层形式联合训练校准器与主干，以最终分类层作校准器即可超越SOTA校准方法。

[阅读原文](https://arxiv.org/abs/2610.13693)

## 内容

arXiv:2610.13693v1 Announce Type: cross
Abstract: Neural networks (NNs), while highly flexible and versatile, are often poorly calibrated. Post-hoc calibration methods adjust the outputs of an already trained model using a separate calibration dataset and additional calibration parameters. This process adds overhead that requires separate optimization of the calibrator and subsequent model selection. In this paper, we show that standard (post-hoc) calibrators can be trained end-to-end with the backbone via a bilevel Stackelberg formulation. This formulation eliminates the need for a separate calibration set or a dedicated calibration loss by jointly optimizing accuracy and calibration using cross-entropy, introducing only one additional hyperparameter: the calibrator learning rate. Although our framework supports calibrators ranging from temperature and matrix scaling to NN layers, our results show that using the final classification layer itself as the calibrator yields accurate, well-calibrated models with no additional parameters. Our approach outperforms SOTA calibrators with minimal added complexity, while also avoiding the multiplicative overhead of separate calibration components in settings such as multi-task learning.
