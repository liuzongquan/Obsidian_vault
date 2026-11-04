---
title: "Whose Effect Is It? How Objectives Inflate Learned Subspace Interventions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05033"
tags: ["激活修补", "分布式对齐搜索", "可解释性"]
---

# Whose Effect Is It? How Objectives Inflate Learned Subspace Interventions

证明正交部分效应一阶相加，学习型子空间干预超过全状态复制源于目标函数而非更纯净的概念定位。

[阅读原文](https://arxiv.org/abs/2611.05033)

## 内容

arXiv:2611.05033v1 Announce Type: new
Abstract: Interpretability often locates concepts by copying part of a language model's state from one input into another (activation patching). A larger output change counts as stronger evidence that this part carries the concept. Methods that learn which part to copy often change the output more than the whole state does. By that reading, learned parts isolate the concept more cleanly. Yet the whole contains the part. So whose effect is this excess, the network's or the method's? Copying the whole state learns nothing, so it shows what the network produces. We prove that, to first order, the effects of orthogonal parts add up to that of the whole. A part therefore exceeds the whole exactly when the rest moves the output back, which does not require isolating the concept more cleanly. Objectives that reward a larger effect select such parts. Distributed alignment search with cross-entropy, for example, exceeds the whole-state copy just before the output on almost all tasks, and inside the network at most sites. In both, changing only its objective to target what the network produces removes most of the excess. It therefore comes largely from the objective, so a larger learned effect alone is not stronger evidence.
