---
title: "FORGE: Fault-Oriented Rework Code Generation for Executable Interlocking Assembly"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02536"
tags: ["FORGE", "装配返工", "FORGE-Bench"]
---

# FORGE: Fault-Oriented Rework Code Generation for Executable Interlocking Assembly

提出FORGE-Bench与FORGE，将互锁装配故障返工生成拆为返工结构化与动作落地，强调可执行恢复程序。

[阅读原文](https://arxiv.org/abs/2611.02536)

## 内容

arXiv:2611.02536v1 Announce Type: new
Abstract: Large language models have demonstrated strong capabilities in structured reasoning and code generation, yet identifying an assembly fault does not guarantee the ability to generate executable rework programs. In interlocking assemblies, a locally plausible repair program may violate blocking dependencies, omit required recovery operations, or terminate in an incorrect configuration. We identify this challenge as fault-conditioned executable rework generation, where models must jointly reason about structural failures and generate programs that restore constrained assembly states. To benchmark this capability, we introduce FORGE-Bench, containing 4,000 tasks across 26 interlocking assemblies with five assemblies held out for evaluating generalization to unseen structures. We further propose FORGE (Fault-Oriented Rework Code Generation for Executable Interlocking Assembly), a structured state-to-program framework that decomposes rework generation into Rework Structuring and Action Grounding. Rework Structuring captures fault-induced recovery dependencies, while Action Grounding maps these dependencies into state-conditioned executable actions. Experiments show that locally reasonable repair code is insufficient for reliable assembly recovery, and that connecting structural recovery reasoning with executable action realization is essential for verified target restoration.
