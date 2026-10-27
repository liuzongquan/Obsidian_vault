---
title: "One Scan is Enough: Demonstration-Free Adaptation for Language-Guided Navigation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33794"
tags: ["Scan2Instruction", "语言导航", "免示范适配"]
---

# One Scan is Enough: Demonstration-Free Adaptation for Language-Guided Navigation

用一次iPhone扫描替代人工示范，RealNav真机成功率85%对基线49%。

[阅读原文](https://arxiv.org/abs/2610.33794)

## 内容

arXiv:2610.33794v1 Announce Type: cross
Abstract: Deploying a language-guided navigation policy in a new building usually means watching it fail. Public-benchmark VLAs degrade scene by scene as layout, appearance, and language drift, and the standard fix of teleoperating fresh trajectories on site does not scale. We replace human demonstration with a single brief iPhone scan. Scan2Instruction compiles that scan into a complete training environment, automatically synthesizing executable navigation episodes with grounded instructions. PRPT-KS then adapts the policy through a closed-form Pareto utility read directly off the reconstructed scene, with no learned critic and no human labels. Across five real environments, the two designs together drive our RealNav to an 85% real-robot success rate, compared with 49% for a RealNav baseline post-trained on human demonstrations, and still achieve 82% in unscanned regions of the same buildings, compared with 41% for the same baseline. Our work turns demonstration-free scene adaptation for language-guided navigation from an aspiration into a working reality.
