---
title: "Selective Knowledge Control for Continual Learning of GUI Agents over Application Streams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06530"
tags: ["GUI Agent", "持续学习", "神经元级梯度"]
---

# Selective Knowledge Control for Continual Learning of GUI Agents over Application Streams

提出激活条件的选择性知识控制方法，通过神经元级梯度截断与正交投影缓解GUI智能体跨应用持续学习的遗忘。

[阅读原文](https://arxiv.org/abs/2609.06530)

## 内容

arXiv:2609.06530v2 Announce Type: replace-cross
Abstract: Continual learning is a crucial capability for Graphical User Interface (GUI) agents to adapt to evolving applications while retaining knowledge acquired from previous applications. Such application streams pose a challenging knowledge modeling problem: new applications often share underlying knowledge with past ones, yet also introduce specific knowledge that must not interfere with historical knowledge. In this paper, we propose activation-conditioned selective knowledge control, a lightweight method that achieves selective knowledge retention via neuron-level gradient manipulation. Our method maintains a compact historical knowledge state to protect highly activated MLP neurons that preserve previous knowledge. When a new application arrives, it performs real-time gradient surgery conditioned on forward activation. Concretely, the protected neurons are categorized into two types: unactivated neurons holding specific knowledge, whose gradients are truncated to prevent interference; and activated neurons holding shared knowledge, whose gradients are orthogonally projected to preserve stability while enabling adaptation. After each application stage, newly identified critical neurons are merged into the historical state for future learning. Empirical evaluations on multi-app sequential benchmark demonstrate that our method effectively mitigates catastrophic forgetting on prior applications while sustaining robust adaptation to new ones.
