---
title: "Validating Quantum Kernels on Medical Foundation Model Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.24597"
tags: ["量子核", "医学嵌入", "QSVM"]
---

# Validating Quantum Kernels on Medical Foundation Model Embeddings

在MIMIC-CXR等医学基础模型嵌入上对比量子核SVM与经典模型，发现优势取决于配置与标签。

[阅读原文](https://arxiv.org/abs/2604.24597)

## 内容

arXiv:2604.24597v2 Announce Type: replace-cross
Abstract: When does a quantum kernel help on medical foundation-model embeddings? We compare quantum kernel support vector machines (QSVMs) with classical models in simulation under a matched protocol on MIMIC-CXR chest radiograph embeddings from three encoders (insurance type, a non-clinical probe), six finding labels, CheXpert, MIMIC-IV-ECHO, ten OpenML tabular datasets, MNIST and Fashion-MNIST. Whether the QSVM wins depends on its configuration and the label. It leads where the label follows its kernel: on non-clinical labels engineered from its own kernel geometry, a two-repetition feature map beats the best tuned classical model by 2.1 (MedSigLIP) and 1.2 (RAD-DINO) percentage points of accuracy after comparator controls, while the one-repetition map shows no lead. On real labels, two settings with 100 and 200 training rows led comparators on reduced features by 4.4 and 2.2 F1 points and replicated on new patients of the same cohort. We detect no difference from class-weighted linear and radial basis function (RBF) SVMs on the same features, with every interval within 1.2 F1 points; a tuned RBF SVM stays 0.3 to 0.6 points ahead, and with the most training rows the two kernels are equivalent within a pre-specified margin of 0.5 points of the area under the ROC curve (AUC). It trails the best tuned classical models, which read the full embedding, by 3.7 to 4.1 F1 points. Between 48 and 96 qubits its kernel concentrates, unless a bandwidth shrinking with qubit count makes it nearly Gaussian. With 4,096 shots per kernel entry, and under simulated noise at up to 8 qubits, the mean F1 stays within 2 points of the exact kernel. Normalising only the training kernel, or an unweighted linear SVM, creates an apparent quantum advantage; before claiming one, match kernel scaling, class weights and tuning, and test ties for equivalence. Code: https://github.com/sebasmos/qml-medimage
