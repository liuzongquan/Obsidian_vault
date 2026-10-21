---
title: "Racer: Hunting GPU Kernel Bugs with Symbolic Equivalence Checking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28429"
tags: ["Racer", "GPU内核", "符号等价"]
---

# Racer: Hunting GPU Kernel Bugs with Symbolic Equivalence Checking

提出PTX层符号等价检查引擎Racer，用形状归约、锁步CTA调度与惯用模板处理并发与不确定结果，在2408个生产内核中发现82个真实缺陷、76个此前未知。

[阅读原文](https://arxiv.org/abs/2610.28429)

## 内容

arXiv:2610.28429v1 Announce Type: cross
Abstract: GPU kernels are critical to the performance of today's AI services, yet the same operators are rewritten repeatedly: for each GPU generation, numeric format, serving regime, and kernel language. Every rewrite must preserve the function computed by the implementation it replaces. Today, this obligation depends almost entirely on differential testing: run the new kernel and a trusted reference on randomly sampled tensors, then compare their outputs within a tolerance. This approach has blind spots that additional test cases cannot eliminate. For example, a logical bug may produce an error smaller than the tolerance required to accommodate a correct optimized kernel.
We propose symbolic equivalence checking, which executes a kernel and its reference on symbolic inputs, turning each output cell into an exact algebraic expression, and then checks whether the paired expressions agree for all inputs. Because these expressions are exact, symbolic equivalence checking distinguishes floating-point error from logical bugs, while a single check covers the entire input space.
We implement Racer, a PTX-level symbolic equivalence checking engine, with three techniques that make this approach practical for production kernels: (1) Shape Reduction to control checking cost, (2) a lockstep CTA scheduler to handle concurrency, and (3) idiom templates with exact numeric refutation for otherwise inconclusive results. Across 2,408 production kernels from 41 collection targets, Racer found 82 real bugs in 23 libraries, including 76 previously unknown bugs and 41 confirmed so far.
