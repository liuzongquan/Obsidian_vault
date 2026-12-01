---
title: "OriGent: Post-Training Hardware Engineering Agents through Scalable Environment Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38637"
tags: ["OriGent", "硬件工程Agent", "RTL"]
---

# OriGent: Post-Training Hardware Engineering Agents through Scalable Environment Synthesis

提出OriGent从硬件仓库PR合成18257个可执行任务，后训练Qwen3.6-35B在HWE-Bench达74.2%。

[阅读原文](https://arxiv.org/abs/2611.38637)

## 内容

arXiv:2611.38637v1 Announce Type: new
Abstract: Post-training coding agents relies on large-scale executable environments, yet building such environments for hardware engineering remains difficult. A single fix often spans register-transfer-level (RTL) circuits, build configurations, and verification code, all checked through repository-specific simulation and electronic design automation (EDA) toolchains; as a result, repository-level interaction data stays scarce. We introduce OriGent, an environment-synthesis and post-training framework that turns merged pull requests from public hardware repositories into executable training tasks. For each candidate change, OriGent restores the pre-fix repository state, builds and validates tests against the reference repair, and drafts a problem statement grounded in those verified checks. Separating reusable toolchain profiles from per-PR task setup produces 18,257 executable tasks across 90 repositories covering RTL design, verification, EDA tools, hardware DSLs, and firmware. Using these environments, we post-train Qwen3.6-35B-A3B with long-context supervised fine-tuning on verified DeepSeek-V4.1 Flash trajectories, followed by synchronous online GRPO on 2,163 difficulty-screened tasks from disjoint repositories. On HWE-Bench v1.1 (417 tasks), the resolve rate rises from 40.8% for the base model to 66.8% after SFT and 74.2% after RL (3-run mean), a gain of 33.4 percentage points. Code, sanitized tasks and trajectories, deduplicated RL container images, and model weights are released at https://github.com/Henry-Jessie/origent and https://huggingface.co/henryen (project page: https://henry-jessie.github.io/origent).
