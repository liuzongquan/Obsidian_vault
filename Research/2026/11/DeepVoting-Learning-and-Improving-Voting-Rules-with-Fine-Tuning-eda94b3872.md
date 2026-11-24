---
title: "DeepVoting: Learning and Improving Voting Rules with Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2408.13630"
tags: ["DeepVoting", "投票规则", "公理化损失"]
---

# DeepVoting: Learning and Improving Voting Rules with Fine-Tuning

提出DeepVoting，以社会选择数据结构为特征学习投票规则，并用公理化损失微调现有规则。

[阅读原文](https://arxiv.org/abs/2408.13630)

## 内容

arXiv:2408.13630v3 Announce Type: replace-cross
Abstract: Recently, social choice theory has been found broadly useful for AI alignment and evaluation, often based on the axiomatic properties for combining preferences provided by social choice functions. However, for many sets of axioms, functions which never violate the axioms are known to not exist, e.g., Arrow's Impossibility Theorem. Recent work on learning novel rules to minimize axiom violations shows the effectiveness of machine learning but explores a limited class of axioms. In this work we show the effectiveness of standard social choice data structures as features for learning existing voting rules, resulting in networks that have better accuracy than past approaches while using an order of magnitude fewer parameters. Subsequently, we develop a process for adding axiomatic properties to existing voting rules. By building novel axiomatic loss functions we are able to use transfer learning to fine-tune existing voting rules in a way that quantitatively preserves their original behaviour while also exhibiting strong adherence to previously absent axiomatic properties, resulting in novel voting rules that are closer to the impossibility frontier than those in the machine learning or theoretical literature.
