---
title: "Improved Wire Lower Bounds for Constant-Depth Threshold Circuits Computing Parity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 62
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00239"
tags: ["阈值电路", "线路下界", "奇偶校验"]
---

# Improved Wire Lower Bounds for Constant-Depth Threshold Circuits Computing Parity

改进常数深度阈值电路计算奇偶校验的线路复杂度下界，把指数基数从2.414降到2。

[阅读原文](https://arxiv.org/abs/2612.00239)

## 内容

arXiv:2612.00239v1 Announce Type: new
Abstract: Impagliazzo, Paturi, and Saks (SICOMP 1997) proved that depth-$d$ threshold circuits with arbitrary real weights computing parity on $n$ bits require $n^{1+\Omega(c^{-d})}$ wires for a constant $c$; the base quoted for the known bounds is $c = 1+\sqrt{2} \approx 2.414$, while the constructions of Paturi and Saks use $n^{1+O(\phi^{-d})}$ wires with $\phi \approx 1.618$. We improve the base to $2$: every such circuit has $\Omega(n^{1+1/\Sigma\_{d-1}}/(\log n)^{15/2})$ wires, where $\Sigma\_{d-1} = (\frac{3}{5}+o(1))\,2^d$; for fixed $d$ this is at least $n^{1+\frac{5}{3}2^{-d}}$. The proof extends Klein's fractional-shift method for hypercube edge slicing to layers of bounded variable read-degree with arbitrary weights, using a dyadic decomposition of each gate's weights. The same restriction lemma improves the exponent of the Impagliazzo--Paturi--Saks gate lower bound by a factor of $4/3$ and gives depth-$d$ threshold-formula lower bounds of $n^{1+\frac{2}{3(d-1)}-o(1)}$; consequently, for every constant $d \ge 6$, depth-$d$ threshold formulas for parity need polynomially more wires than depth-$d$ threshold circuits. Finally, we show that our single-step analysis is tight, up to polylogarithmic factors, for interior product-rounding schemes with constant margin, and we show what a stronger single-step lemma would imply for hypercube edge slicing and for wire complexity.
