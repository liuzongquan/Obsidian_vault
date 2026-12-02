---
title: "WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02298"
tags: ["WebRelay", "浏览器智能体", "长程任务"]
---

# WebRelay: Plan-First Synthesis of Verifiable Long-Horizon Tasks for Browser Agents

提出WebRelay计划优先合成可验证浏览器长程任务，构建LH-LiveWeb；七个前沿模型严格成功率45%至70%，答案-only评分高估18至33点。

[阅读原文](https://arxiv.org/abs/2612.02298)

## 内容

arXiv:2612.02298v1 Announce Type: new
Abstract: Long-horizon browser tasks require agents to gather live evidence across websites, carry intermediate values across steps, and synthesize structured artifacts. However, agents may rely on parametric knowledge rather than page content, thus producing plausible yet unsupported results. Furthermore, answer-only grading misses such failures in the execution process. Therefore, we address this with WebRelay, a plan-first, phrase-last synthesis framework that locks cross-site routes, deliverables, and trajectory-checkable requirements over a 517-site typed information-flow graph before a language model chooses entities and phrases goals, yielding 3,549 tasks. From this pool, we curate LH-LiveWeb, 100 human-audited live-web tasks across 100 distinct hosts with page-grounded, drift-tolerant answer keys, evaluated across artifact, process, and answer layers from recorded trajectories and screenshots. To unify execution, training, and evaluation, we develop BrowseHarness, an integrated browser infrastructure that pairs consistent live interaction with grounding gates filtering covert execution shortcuts from teacher trajectories. On LH-LiveWeb, seven frontier models achieve 45.0% to 70.0% strict success, averaging 56.7%, whereas answer-only grading overstates performance by 18 to 33 percentage points. Comparing four agent harnesses across the same five frontier models reveals a performance spread of nearly 20 points, with BrowseHarness ranking highest in mean delivery and performing on par with the best in strict success. Fine-tuning Qwen3.5-9B and Qwen3.5-27B solely on 733 verified WebRelay trajectories lifts strict success from 10.3% and 14.7% to 35.0% and 57.3%, placing the 27B model within the frontier range, and these gains transfer to three external web benchmarks.
