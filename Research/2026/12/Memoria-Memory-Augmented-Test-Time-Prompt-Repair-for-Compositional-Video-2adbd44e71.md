---
title: "Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01465"
tags: ["Memoria", "提示修复", "组合视频生成"]
---

# Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation

提出记忆增强框架Memoria，将测试时提示修复建模为跨样本经验积累，在T2V与I2V基准上组合指令遵循相对提升最高达16.8%与26.0%。

[阅读原文](https://arxiv.org/abs/2612.01465)

## 内容

arXiv:2612.01465v1 Announce Type: new
Abstract: Recent video generators produce visually compelling clips but remain unreliable at following compositional instructions involving multiple interacting elements. One key contributing factor is prompt-form sensitivity: semantically equivalent prompts can elicit substantially different responses from the same frozen generator. Existing methods either rewrite prompts without observing the generated video or diagnose each video without storing reusable repair experience in an explicit external memory. We introduce Memoria, a memory-augmented framework that exploits recurring repair patterns across related failure conditions by formulating test-time prompt repair as cross-sample experience accumulation. Memoria uses temporally localized diagnosis, induces condition-qualified experience from before--after repair evidence, and consolidates repeatedly supported directions into memory rules while withholding conflicting evidence. At inference, it applies only rules whose conditions match a newly diagnosed failure. Across T2V and I2V benchmarks, Memoria consistently improves compositional instruction following, with relative gains of up to 16.8\% and 26.0\%, respectively, over the state-of-the-art prompt enhancement baseline.
