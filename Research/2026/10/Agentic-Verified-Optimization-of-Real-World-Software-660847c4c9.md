---
title: "Agentic Verified Optimization of Real-World Software"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30188"
tags: ["Aqueduct", "Lean 4", "形式验证优化"]
---

# Agentic Verified Optimization of Real-World Software

提出带机器可验证等价性证明的程序优化，Aqueduct迁移C/C++/Go/Rust到Lean，为Verina的156个实现生成更快的已证明重写。

[阅读原文](https://arxiv.org/abs/2610.30188)

## 内容

arXiv:2610.30188v1 Announce Type: cross
Abstract: Program optimization aims to improve performance while preserving behavior. Coding agents can already make programs faster by changing algorithms, data structures, and execution strategies. However, existing equivalence checks mostly rely on tests, which agents have been shown to exploit, passing the tests without preserving the intended behavior. We propose agentic verified optimization, in which an agent produces a faster implementation together with a machine-checked proof of equivalence to the existing one. Because the existing implementation serves as the specification, the task avoids the specification-writing bottleneck of verified code generation, and recent advances in theorem proving make the proofs attainable. We formulate the task at the function and repository levels in Lean 4, where programs can be both executed and reasoned about. Few real-world applications are written in Lean, so we develop Aqueduct, an agentic framework that migrates C, C++, Go, and Rust programs into native Lean, validates each port by differential testing against its original. On the 189 reference implementations in Verina, agents produce faster proved rewrites for 156, including algorithmic changes such as replacing exponential recursion with dynamic programming. On 17 migrated applications, their 92 proved rewrites speed up 47 of 51 application scenarios. These application-level gains are smaller than the function-level ones, making the choice of functions to optimize an important problem. Current agents can thus already carry out verified optimization on both standalone functions and applications migrated from real programs. We discuss the remaining challenges and the steps toward verified optimization in production.
