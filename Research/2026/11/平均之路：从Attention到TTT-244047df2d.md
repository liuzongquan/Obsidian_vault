---
title: "平均之路：从Attention到TTT"
source: "苏剑林 科学空间"
category: "Research"
score: 82
published: "2026-11-01T16:36:00+08:00"
link: "https://spaces.ac.cn/archives/11993"
tags: ["线性Attention", "TTT", "平均操作"]
---

# 平均之路：从Attention到TTT

苏剑林提出从分布推广出发的三步平均操作，建立Attention与TTT的近似联系，DeltaNet、MesaNet为其特例。

[阅读原文](https://spaces.ac.cn/archives/11993)

## 内容

在文章[《将Softmax Attention线性化为Gated DeltaNet》](https://kexue.fm/archives/11823)中，我们提供了一个将Softmax Attention线性化为Gated DeltaNet的参考过程，它演示了我们可以从Softmax Attention出发，逐步引入近似，最后得到一个线性模型。这个结果并不一定有多实用，但它能帮助我们更好地理解Linear Attention背后的近似与代价。

本文则提供一条新的线性化路线，它从分布推广出发，引入三步平均操作，建立起了Attention与TTT的近似联系，在这个大框架下，DeltaNet、MesaNet自然地作为它的特例出现。

## 推广定义

给定向量$\boldsymbol{q},\boldsymbol{k}\_1,\cdots,\boldsymbol{k}\_n,\boldsymbol{v}\_1,\cdots,\boldsymbol{v}\_n$，Softmax Attention定义为  
\begin{equation}\boldsymbol{o} = \sum\_{i=1}^n a\_i \boldsymbol{v}\_i, \qquad a\_i = \frac{e^{\boldsymbol{q}\cdot \boldsymbol{k}\_i}}{Z},\qquad Z = \sum\_{i=1}^n e^{\boldsymbol{q}\cdot \boldsymbol{k}\_i}\end{equation}

[[...]](https://spaces.ac.cn/archives/11993 "平均之路：从Attention到TTT")
