---
title: "Robustness Verification of an Autonomous Underwater Vehicle-based Plankton Classifier"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.04453"
tags: ["浮游生物分类", "可达性分析", "神经ODE"]
---

# Robustness Verification of an Autonomous Underwater Vehicle-based Plankton Classifier

基于可达性分析为水下机器人浮游生物神经ODE分类器提供鲁棒性验证，可自动过滤模糊数据。

[阅读原文](https://arxiv.org/abs/2607.04453)

## 内容

arXiv:2607.04453v2 Announce Type: replace-cross
Abstract: The assessment of planktonic standing stocks and microorganism structures is critical for understanding upper ocean biological processes. Currently, autonomous underwater vehicles (AUVs) equipped with in-situ optical imaging and artificial intelligence (AI) methods offer a promising solution for persistent surveillance, mapping and monitoring of planktonic life. However, current AI methods often lack robustness in dynamic, unstructured environments, where environmental noise and non-biological artifacts lead to frequent misclassifications. Standard convolutional neural network (CNN) classifiers often struggle with such conditions, leading to misclassifications that require time-consuming manual validation by marine biologists. To address this issue, we propose a novel robustness verification framework for in-situ plankton classifiers based on reachability analysis. We also introduce a continuous-time neural ordinary differential equation (neural ODE) classification model leveraging the high-resolution imaging capabilities of the SilCam particle imager. In this paper, we demonstrate the effectiveness of the proposed framework by formally verifying the robustness of the neural ODE model against environmental perturbations. We demonstrate that our verification framework acts as an automated filter providing formal guarantees of model stability against ambiguous data, thereby improving the reliability of autonomous sampling and reducing the post-processing workload.
