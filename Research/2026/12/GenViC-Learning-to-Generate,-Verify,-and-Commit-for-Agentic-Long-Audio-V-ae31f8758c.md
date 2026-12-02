---
title: "GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01798"
tags: ["GenViC", "音视频生成", "导演策略"]
---

# GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation

提出GenViC智能体框架，学习生成-验证-提交决策以生成长音视频；在需求级视觉与动作合规上表现最佳，并获人类偏好最高。

[阅读原文](https://arxiv.org/abs/2612.01798)

## 内容

arXiv:2612.01798v1 Announce Type: new
Abstract: Long, coherent multi-shot audio-video generation requires more than independently generating and concatenating short clips. Each realized shot may introduce identity, action, dialogue, or audio errors that enter persistent memory and propagate to subsequent shots. Existing agentic systems provide planning, retrieval, and refinement operations, but their post-generation reactions and memory updates are typically controlled by fixed pipelines or test-time search rather than learned from requirement-level feedback. We introduce GenViC, an agentic framework that learns a Director for a Generate-Verify-Commit (GVC) decision process above a frozen memory-text-to-audio-video (MT2AV) generator. The Adaptive GVC Director Policy maps the evolving multimodal state and verification evidence to executable actions for memory selection, prompt rewriting, generation, acceptance, repair, and commitment. The State-Aware AV Verification and Memory Consolidation evaluates each candidate against visual, action, and audio requirements and admits only accepted, quality-screened results to trusted memory. The Restorable-Prefix Group Policy Optimization restores verified story prefixes and compares same-prefix current-shot trajectories using multi-dimensional rewards, avoiding expensive replay from the beginning of each story. The Director is first initialized through supervised fine-tuning on human tool-use demonstrations and is subsequently optimized with group relative policy optimization (GRPO). Across the compared methods, GenViC achieves the best overall performance, with particularly strong gains in requirement-level visual and action compliance. Human evaluation also assigns GenViC the highest multi-method preference. Demonstrations with Seedance 2.0 further suggest that the GVC decision interface can be paired with a different audio-video generator.
