---
title: "When to Commit and When to Defer: Maturing Markov Decision Processes under Refining Information and Expiring Opportunities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18820"
tags: ["MMDP", "马尔可夫决策", "延迟决策"]
---

# When to Commit and When to Defer: Maturing Markov Decision Processes under Refining Information and Expiring Opportunities

提出成熟型MDP框架刻画信息渐明与机会过期下的承诺/延迟决策，并给出延迟充分条件。

[阅读原文](https://arxiv.org/abs/2606.18820)

## 内容

arXiv:2606.18820v3 Announce Type: replace-cross
Abstract: Sequential decisions often become better informed as action opportunities expire. We introduce Maturing Markov Decision Processes (MMDPs), a structured subclass of augmented finite-horizon Markov decision processes, for organizing when to commit and when to defer. The Expiring-Actions-First Principle provides a sufficient condition for deferral based on information gain and delay loss. When this condition cannot be certified, model bounds guide which persistent actions remain eligible. This structure motivates stage-local policies, action abstraction, and policy-guided planning. Replenishment experiments show improved learning and test performance under the MMDP interface and, in the primary setting, a larger test-performance gain from forecast refinement. With costly deferral, the onset of MMDP's advantage over fixed deferral is consistent with the theoretical analysis, illustrating how the extended Expiring-Actions-First Principle can guide which persistent actions to consider early. In the synthetic cash-management task, MMDP improves PPO's test returns across both network sizes, and this advantage persists with action abstraction and policy-guided search in the larger network. A production-scale cash-management case study adds complementary evidence. In maze navigation, MMDP yields larger gains in the more complex of the two settings. Taken together, these results show that the MMDP formulation can improve learning and planning in settings with refining information and expiring opportunities.
