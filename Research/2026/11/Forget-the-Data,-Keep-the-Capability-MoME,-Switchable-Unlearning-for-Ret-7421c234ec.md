---
title: "Forget the Data, Keep the Capability: MoME, Switchable Unlearning for Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36858"
tags: ["MoME", "可切换遗忘", "检索模型"]
---

# Forget the Data, Keep the Capability: MoME, Switchable Unlearning for Retrieval

提出MoME，将主干拆为核心与寄生参数并梯度隔离，无需重训即可切换Full/Core删除个人数据并保持检索。

[阅读原文](https://arxiv.org/abs/2610.36858)

## 内容

arXiv:2610.36858v2 Announce Type: replace
Abstract: Privacy compliance requires re-identification models to selectively forget individuals while preserving their ability to recognize others. For this, we present $\textbf{MoME}$, a switchable framework that can adapt pre-trained backbones for privacy compliance, allowing the same model to switch between $\textbf{Full}$ mode for standard inference and $\textbf{Core}$ mode for unlearned inference. MoME splits one backbone into $\textit{core parameters}$ that preserve retrieval and zero-initialized $\textit{parasitic parameters}$ that carry the full-data knowledge, and training them under $\textit{gradient isolation}$ so the core never receives a forget-set gradient. Disabling the branch yields $\textbf{Core}$, which satisfies a request to delete a person's training data, and enabling it yields $\textbf{Full}$, which retains what the deleted data taught, so honoring the request is a flag flip rather than a retraining run. We prove $\textbf{Core}$ independent of the forget set up to an audited set of coupling channels and introduce the rank-based $\textit{Forgetting-Rank}$ statistic to audit that independence in a trained model. On Market-1501, VeRi-776 and RegDB, $\textbf{Core}$ reads at a retrained reference under three membership attacks while retrieving above it, and the retrieval advantage carries to ResNet and CLIP backbones. Code and weights are available at https://github.com/Jingong-Chen/MoME
