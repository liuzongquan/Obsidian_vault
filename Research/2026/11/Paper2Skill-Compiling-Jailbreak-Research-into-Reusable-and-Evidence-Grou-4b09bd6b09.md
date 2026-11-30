---
title: "Paper2Skill: Compiling Jailbreak Research into Reusable and Evidence-Grounded Evaluation Skills"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36904"
tags: ["Paper2Skill", "越狱评测", "红队技能"]
---

# Paper2Skill: Compiling Jailbreak Research into Reusable and Evidence-Grounded Evaluation Skills

Paper2Skill把越狱研究编译为可复用评测技能包，1960组案例实测合并攻击成功率76.02%，接近原论文均值。

[阅读原文](https://arxiv.org/abs/2611.36904)

## 内容

arXiv:2611.36904v1 Announce Type: new
Abstract: We introduce Paper2Skill, a framework for converting jailbreak research into reusable evaluation Skills through evidence-grounded compilation. Integrating published methods into automated evaluation requires substantial manual effort to recover attack mechanisms, applicability conditions, and interaction strategies from heterogeneous descriptions. Paper2Skill extracts an attack-chain IR, deterministically compiles it into standardized Skill packages, and uses a shared pipeline to instantiate and evaluate behavior-specific cases. Experiments cover 30 Skills, 12 source-information conditions, method reproduction, and a component comparison. Across six methods and 1,960 planned case-target evaluations, the pooled planned-case attack success rate (ASR) is 76.02%, with 89.85% definite-judgment coverage. The paper-weighted mean ASR is 72.65%, close to the source-study mean of 72.86%. Differences from the corresponding source-study rates range from -34.00 to +37.50 percentage points across methods. Skill construction averages approximately 33,166 tokens per paper, indicating a relatively low token burden for method-asset construction. The full conversion path attains a method-fidelity score of 87.94 in the descriptive component comparison. Under the task criterion, the planned-case success rate is 60.56% for head/middle/tail excerpts and 33.33% for prefix excerpts. These results support the use of structured compilation and evidence constraints to convert research knowledge into reusable red-team evaluation assets.
