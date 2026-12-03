---
title: "Co-Design Bench: Multimodal Collaborative Coding Evaluation for Agentic Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35138"
tags: ["Co-Design Bench", "编码Agent", "基准"]
---

# Co-Design Bench: Multimodal Collaborative Coding Evaluation for Agentic Models

发布273个真实用户改版任务的多模态协作编码基准，最强模型仅26.4%任务全项达标。

[阅读原文](https://arxiv.org/abs/2610.35138)

## 内容

arXiv:2610.35138v2 Announce Type: replace
Abstract: Real users ask coding agents to revise existing applications, yet seemingly correct revisions can still leave their requirements unmet. We introduce Co-Design Bench, a reference-free benchmark of 273 application-revision tasks curated from 37,463 deduplicated queries across 26,314 real user coding sessions. Task selection favors difficult, verifiable requests with historical failure signals, including user reformulations and rollbacks. The tasks retain users' revision goals and available context, pairing runnable starting applications and normalized requests with 2,331 hidden expert-authored acceptance criteria. Its Multimodal Editing (ME) and Repository Editing (RE) tracks cover localized edits with optional image, audio, video, or document inputs and coordinated changes across components, state, and data flow. Our judge-then-refute protocol evaluates these criteria using source and browser evidence, challenges positive judgments with a separate verifier, and audits visual and interaction evidence without requiring gold code or target screenshots. Under a shared agentic harness, the strongest of ten model endpoints passes an average of 69.9% of criteria per task but meets every criterion on only 26.4% of tasks. Despite similar mean criterion completion, full-pass rates average 23.5% for ME and 9.5% for RE. The results show a gap between criterion-level completion and full-task acceptance under the benchmark rubrics for real-user revision requests.
