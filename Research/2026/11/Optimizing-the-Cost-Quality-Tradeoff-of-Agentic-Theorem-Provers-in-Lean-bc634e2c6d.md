---
title: "Optimizing the Cost-Quality Tradeoff of Agentic Theorem Provers in Lean"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04883"
tags: ["Lean定理证明", "成本优化", "PutnamBench"]
---

# Optimizing the Cost-Quality Tradeoff of Agentic Theorem Provers in Lean

为Lean智能体证明器加控制平面，按失败轨迹估计成功概率与成本，PutnamBench成本降28.2%。

[阅读原文](https://arxiv.org/abs/2606.04883)

## 内容

arXiv:2606.04883v4 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly used in workflows for generating formal proofs in Lean. These workflows often decompose problems into smaller lemmas, sample many proof attempts, and use compiler feedback to guide search. However, they can be prohibitively expensive, often spending substantial compute on attempts that ultimately fail. In this work, we address this problem with an action routing agent that consists of a data plane and a control plane. The data plane generates natural-language lemma decompositions, formalizes them in Lean, and samples proof attempts for the resulting theorem and lemma targets. The control plane observes previous failed Lean attempts, estimates both the likelihood of success and the cost of another attempt, and decides whether to continue proving the current target or restart from a new breakdown. On a subset of PutnamBench, our agent decreases the cost by 28.2% over a fixed-step baseline on average, preserving performance while using substantially less compute. These results suggest that failed Lean trajectories provide actionable signals for cost-aware resource allocation in agentic theorem proving.
