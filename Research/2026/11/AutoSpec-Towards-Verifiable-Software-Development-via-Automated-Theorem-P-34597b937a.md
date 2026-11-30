---
title: "AutoSpec: Towards Verifiable Software Development via Automated Theorem Proving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37395"
tags: ["AutoSpec", "定理证明", "Rust转Lean"]
---

# AutoSpec: Towards Verifiable Software Development via Automated Theorem Proving

AutoSpec构建Rust到Lean工具链与159个测试用例，让编码智能体自动证明程序实现的数学规格。

[阅读原文](https://arxiv.org/abs/2611.37395)

## 内容

arXiv:2611.37395v1 Announce Type: cross
Abstract: Formal verification offers guarantees beyond software testing, but brings significant technical challenges as trade off. We present AutoSpec, a Rust-to-Lean toolchain and benchmark that enables coding agents to prove mathematical specifications of existing program implementations. Our toolchain extends translation-based verification to numerical algorithms, by connecting program computation with Lean's mathematical abstraction. Our benchmark comprises 159 testcases across nine algorithmic domains and, to our knowledge, is the first to decouple implementation from specification proving and evaluate strong interactive coding agents. We further provide the first systematic analysis of proof structure and agent behaviour in this setting, identifying structural reasoning and verification-specific knowledge acquisition as key challenges. Based on these findings, we provide valuable insights suggesting concrete directions for future vericoding systems.
