---
title: "SWE-Ladder: Learning to Localize, Reproduce, and Patch via Progressive Privileged Self-Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.33667"
tags: ["SWE-Ladder", "SWE-bench", "阶段自蒸馏"]
---

# SWE-Ladder: Learning to Localize, Reproduce, and Patch via Progressive Privileged Self-Distillation

提出SWE-Ladder，将验证修复拆为定位、复现、打补丁三阶段特权自蒸馏，SWE-bench Verified pass@1由9.6%升至16.4%。

[阅读原文](https://arxiv.org/abs/2610.33667)

## 内容

arXiv:2610.33667v2 Announce Type: replace
Abstract: Resolving a repository-level issue typically requires a software-engineering (SWE) agent to localize the faulty code, reproduce the failure, and patch the code. Reinforcement learning trains such agents from a single test result on the final patch, while on-policy self-distillation (OPSD) adds token-level supervision from a teacher with privileged evidence, exposing the full reference patch at every step. Neither provides stage-specific guidance for localization or reproduction. We propose SWE-Ladder, which turns the verified repair of each training instance into stage-specific evidence: the changed files and lines for localization, the fail-to-pass tests for reproduction, and the diff for patching. A rule-based router assigns each step of an end-to-end rollout to a stage based on its tool call, a frozen teacher sees only the matching evidence, and the stages are distilled in repair order while GRPO optimizes the full trajectory. With Qwen3-4B-Instruct-2507 on SWE-bench Verified under the R2E-Gym scaffold, SWE-Ladder improves pass@1 from 9.6% to 16.4%, compared with 10.4% for GRPO and 12.4% for OPSD with the full patch. Under the OpenHands scaffold, it improves pass@1 from 13.0% to 17.6%. Reversing the stage order under R2E-Gym reduces pass@1 to 11.4%.
