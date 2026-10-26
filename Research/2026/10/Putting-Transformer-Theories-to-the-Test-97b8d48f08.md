---
title: "Putting Transformer Theories to the Test"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32104"
tags: ["Transformer", "长度泛化", "注意力"]
---

# Putting Transformer Theories to the Test

将七种Transformer理论映射到统一任务预测矩阵，并用实验检验其成功与失败。

[阅读原文](https://arxiv.org/abs/2610.32104)

## 内容

arXiv:2610.32104v1 Announce Type: cross
Abstract: Several formal theories have been developed to characterize the capabilities and limitations of the transformer architecture, each employing different abstractions that capture different features of the architecture. Due to the differences in their underlying assumptions and conceptual frameworks, these theories can disagree in their predictions about what tasks transformers find easy or hard. We map out seven theories of transformer capability (Star-free, $\mathsf{AC}^0$, $\mathsf{TC}^0$, C-RASP, MPC, BAPO, and Sensitivity) and translate their results into a common matrix of predictions across a suite of tasks covering different computational structures. We provide new theoretical results to complete this matrix. We then evaluate theoretical predictions through controlled experiments measuring in-distribution sample complexity, length generalization, and pretrained language model performance. We find that no single theory explains the observed pattern of successes and failures. When a theory does not capture the transformer behaviors relevant to a task, its predictions break down; for instance, we show that the $k$-hop induction task is predicted hard by C-RASP because it does not model content-dependent attention, but we train small transformers on this task that length-generalize. Similarly, theories assuming hard attention like $\mathsf{AC}^0$ and BAPO predict binary majority to be hard, for which we also find success in practice. Together, our results point to several specific features that a theory of transformers must capture: soft rather than hard attention, dynamic content-dependent retrieval, bounded computation at each position, an account of learnability and inductive biases, and a combination of upper and lower bounds.
