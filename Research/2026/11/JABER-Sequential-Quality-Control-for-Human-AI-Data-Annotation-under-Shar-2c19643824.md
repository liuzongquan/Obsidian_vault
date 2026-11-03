---
title: "JABER: Sequential Quality Control for Human-AI Data Annotation under Shared Bias"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02892"
tags: ["JABER", "标注质检", "共享偏差"]
---

# JABER: Sequential Quality Control for Human-AI Data Annotation under Shared Bias

提出偏差感知顺序质检框架JABER，联合建模标签正确性与共享偏差，质检损失平均降4.65%。

[阅读原文](https://arxiv.org/abs/2611.02892)

## 内容

arXiv:2611.02892v1 Announce Type: new
Abstract: High-quality annotations are essential for training and evaluating artificial intelligence (AI) systems. Quality control (QC) often acquires additional human or AI judgments before accepting a label. Nevertheless, shared biases can cause correlated judgments, leading conventional methods to mistake repeated agreement for independent evidence of correctness. To address this challenge, we propose JABER (Joint Alias-Preserving Belief for Evidence Routing), a bias-aware sequential QC framework that maintains a joint Bayesian posterior over label correctness and shared biases to guide evidence acquisition and termination decisions. Building on this posterior, we develop a finite-horizon algorithm that selects evidence-acquisition and termination actions to minimize expected QC loss under resource constraints. Our theoretical analysis shows that conditional-independence updating can become arbitrarily confident in an incorrect label under persistent shared bias. We further identify when repeated inspections cannot distinguish a correct label from an incorrect label supported by shared bias, when obtaining a new label can resolve this ambiguity, and why modeling the dependence between label correctness and shared bias can be necessary for QC decisions. Our experiments show that JABER reduces expected QC loss by an average of 4.65% compared with a method maintaining separate label correctness and bias probabilities when shared bias makes repeated inspections unreliable. Further, JABER's finite-horizon planning, which evaluates outcomes of successive QC actions, reduces expected QC loss by an average of 10.05% compared with a one-step lookahead method. In real-API experiments on FEVER, JABER achieves zero labeling errors while reducing QC costs by 2.67% and 16.99% compared with marginal-based belief modeling and one-step lookahead methods, respectively.
