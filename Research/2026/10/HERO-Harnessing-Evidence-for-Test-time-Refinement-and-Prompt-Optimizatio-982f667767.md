---
title: "HERO: Harnessing Evidence for Test-time Refinement and Prompt Optimization in Program Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19184"
tags: ["HERO", "harness优化", "程序生成"]
---

# HERO: Harnessing Evidence for Test-time Refinement and Prompt Optimization in Program Generation

提出HERO用执行验证的成功与失败信号做离线与测试时harness优化，pass@1提升7.6点。

[阅读原文](https://arxiv.org/abs/2610.19184)

## 内容

arXiv:2610.19184v2 Announce Type: replace
Abstract: Harness optimization improves LLMs by refining reusable prompts and scaffolding, yet requires further adaptation for program generation tasks such as text-to-SQL and text-to-Python. Existing methods often rely on LLM reflectors to propose harness updates, which can fix observed failures but also disrupt previously correct behavior. Text-to-code tasks offer a natural way to mitigate this issue: we can execute generated outputs, allowing us to evaluate and verify the effects of proposed updates directly. Building on this signal, we introduce HERO Harnessing Evidence for Refinement and Optimization), which combines offline and test-time harness optimization. At the first stage, HERO learns reusable prompt updates from execution-verified successes and failures and validates candidate revisions before adoption. At test time, we treat the generated code as an instance-specific harness and refine it using execution feedback. Across four SQL, Cypher, and Python benchmarks, HERO achieves the best offline performance, improving pass@1 by 7.6 points over the initial prompt, while test-time refinement adds another 2.0 points and improves execution efficiency.
