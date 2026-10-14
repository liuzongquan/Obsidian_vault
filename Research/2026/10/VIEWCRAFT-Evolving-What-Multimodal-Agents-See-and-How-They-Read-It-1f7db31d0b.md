---
title: "VIEWCRAFT: Evolving What Multimodal Agents See and How They Read It"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15915"
tags: ["ViewCraft", "多模态Agent", "证据接口"]
---

# VIEWCRAFT: Evolving What Multimodal Agents See and How They Read It

提出ViewCraft联合进化可执行证据接口与阅读流程，8个基准平均提升6.1分。

[阅读原文](https://arxiv.org/abs/2610.15915)

## 内容

arXiv:2610.15915v1 Announce Type: new
Abstract: Reusable skills improve multimodal agents without updating model weights, but their effectiveness depends on both the evidence presented and the procedure used to read it. We introduce ViewCraft, which jointly evolves an executable evidence interface and its reading procedure. The interface selects, transforms, and organizes observations; the reader interprets the resulting views. Failure traces guide revisions, replay and paired evaluation retain useful changes, and interface projection recovers visual edits from eligible rejected joint proposals. Across eight benchmarks, ViewCraft improves over direct execution by an average of $6.1$ points in task score, with gains on every benchmark. The advantage persists at a matched input-token budget. On all five multi-source tasks, the learned interface uses 8%-15% fewer input tokens than Initial skill. The learned skills also transfer across executors and outperform direct execution in every evaluated transfer, supporting evidence construction and reading as a coupled, reusable skill.
