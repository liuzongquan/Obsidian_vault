---
title: "连续化 Softmax Attention"
source: "苏剑林 科学空间"
category: "Research"
score: 80
published: "2026-10-19T22:21:00+08:00"
link: "https://spaces.ac.cn/archives/11980"
tags: ["Softmax Attention", "连续化", "Continuum Attention"]
---

# 连续化 Softmax Attention

苏剑林解读《Continuum Attention》论文，分析把 Softmax Attention 连续化再离散化的推导与结果。

[阅读原文](https://spaces.ac.cn/archives/11980)

## 内容

Softmax Attention想必大家已经不陌生，它是定义在有限向量集合下的一个加权混合算子。文章[《Continuum Attention》](https://papers.cool/arxiv/2610.20586)提出了一个很有意思的想法——将注意力连续化。这让笔者想起，之前在[《为什么DeltaNet要加L2 Normalize？》](https://kexue.fm/archives/11486)介绍的[EFLA](https://arxiv.org/abs/2512.12602)也是将离散RNN连续化，然后又重新离散化，得到一些有意思的结果，类似的还有早期的[SSM](https://kexue.fm/tag/ssm/)系列工作。

这样看来，“连续化—离散化”似乎是一条屡试不爽的探索路径。那么，Softmax Attention连续化又能得到什么有意思的结果呢？让我们一起来品鉴一番。

## 问题描述

标准的Softmax Attention定义为  
\begin{equation}\boldsymbol{o}\_t = \frac{\sum\_{i=1}^t e^{\boldsymbol{q}\_t\cdot\boldsymbol{k}\_i} \boldsymbol{v}\_i}{\sum\_{i=1}^t e^{\boldsymbol{q}\_t\cdot\boldsymbol{k}\_i}}\end{equation}

[[...]](https://spaces.ac.cn/archives/11980 "连续化 Softmax Attention")
