---
title: "Lean Census: A Distributional Analysis of AI-Generated Lean Code"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28430"
tags: ["Lean Census", "AI生成Lean", "代码分布"]
---

# Lean Census: A Distributional Analysis of AI-Generated Lean Code

比较人写与AI生成Lean库的代码统计分布，发现AI库内联声明更多、证明更长、实例更少。

[阅读原文](https://arxiv.org/abs/2611.28430)

## 内容

arXiv:2611.28430v1 Announce Type: cross
Abstract: We compare two human-written and four AI-generated Lean libraries with Mathlib through the distributions of simple statistics of their code. For each library we measure inline claims in proofs, proof length, how often each declaration is used, and design choices such as instances and private declarations, and we read each against the variation among Mathlib's own areas. The AI-generated libraries have more inline claims per theorem, longer proofs, fewer instances, and more private declarations than the human-written ones. We release the code for the analysis as a package, lean-census, at https://github.com/project-numina/lean-census.
