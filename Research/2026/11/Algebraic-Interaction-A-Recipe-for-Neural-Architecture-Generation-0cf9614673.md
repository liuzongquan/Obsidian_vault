---
title: "Algebraic Interaction: A Recipe for Neural Architecture Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18649"
tags: ["代数交互", "架构生成", "特征代数"]
---

# Algebraic Interaction: A Recipe for Neural Architecture Generation

提出代数交互配方，固定路由与算子组合、替换特征代数，在线性注意力、Mamba与等变网络上验证精度、效率与对称性。

[阅读原文](https://arxiv.org/abs/2611.18649)

## 内容

arXiv:2611.18649v1 Announce Type: cross
Abstract: We introduce an algebraic foundation for neural architecture design in which convolution, attention, state-space models, and equivariant layers are expressed through compositions of bilinear product operators over two structures: a position algebra governing positional routing and a feature algebra governing feature interactions. This decomposition makes routing, feature algebra, and operator composition explicit design variables.We focus on the feature-algebra axis through an Algebraic Recipe: fix the routing and operator composition of an existing architecture while replacing its feature algebra. This preserves the information-flow structure while allowing computational and symmetry properties to be modified through algebraic specification.We instantiate the recipe in linear attention, Mamba, and equivariant networks. Structure-constant and Clifford algebras improve accuracy at comparable parameter count in linear attention; structure-constant algebras yield up to $3\times$ faster training and inference in Vision Mamba at competitive accuracy; and an $\mathrm{SO}(3)$-representation algebra provides rotational equivariance by construction. These results demonstrate that feature algebra alone can control accuracy, efficiency, and symmetry without redesigning positional routing.This turns algebraic structure into an explicit design variable and reduces architecture design, within our framework, to algebraic specification.
