---
title: "VEDIT-Bench: A Unified Benchmark for Evaluating Coding Agents on Programmatic Video Editing from Undescribed Instructions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38660"
tags: ["VEDIT-Bench", "视频编辑Agent", "程序化编辑"]
---

# VEDIT-Bench: A Unified Benchmark for Evaluating Coding Agents on Programmatic Video Editing from Undescribed Instructions

提出VEDIT-Bench，含678个视频条件程序化编辑任务，评估编码Agent推断隐含编辑后果的能力。

[阅读原文](https://arxiv.org/abs/2611.38660)

## 内容

arXiv:2611.38660v1 Announce Type: new
Abstract: Programmatic dynamic visual artifacts, such as animations, simulations, and interactive visualizations, are specified by executable programs, which makes them parametric, controllable, and reproducible. In practice, coding agents are often tasked with editing these artifacts given only a rendered video and an underspecified natural language instruction that states the primary modification while leaving its structural, quantitative, and temporal consequences implicit. We formulate this task as video-conditioned programmatic editing from undescribed instructions: without access to the original source code, an agent must reconstruct the underlying scene, execute the explicit edit, propagate its implicit consequences over time, and preserve all unaffected content and dynamics. To evaluate this capability, we introduce VEDIT-Bench, which comprises 678 editing tasks across 226 source scenes spanning seven domains and three program families. These tasks are organized into three escalating difficulty tiers, namely L1 for local edits, L2 for linked updates, and L3 for rule or structural changes, and are paired with time-anchored Direct, Derived, and Invariant metrics. Evaluating eight frontier coding agents reveals that while local edits barely differentiate models, performance degrades sharply on L3 tasks, accompanied by a substantial rank reshuffle and a pronounced drop in dependent updates. These results indicate that current coding agents can execute the stated change and preserve the rest of the video, but struggle to infer the latent intent of an instruction and carry its consequences into the program. The project page is https://haoyuyao.github.io/VEDIT-Bench.
