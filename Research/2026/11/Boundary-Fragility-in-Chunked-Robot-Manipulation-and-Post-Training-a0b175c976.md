---
title: "Boundary Fragility in Chunked Robot Manipulation and Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35684"
tags: ["机器人操作", "边界脆弱性", "流匹配"]
---

# Boundary Fragility in Chunked Robot Manipulation and Post-Training

分析机器人操作分块执行中的边界脆弱性，提出接触边界干预使异步完成率从41.4%升至90.6%。

[阅读原文](https://arxiv.org/abs/2611.35684)

## 内容

arXiv:2611.35684v1 Announce Type: cross
Abstract: Foundation models for robot manipulation bridge slow inference and fast control by executing a chunk of future actions open-loop per query, yet frequently fail during fine contact, unseen resistance, and retries. Existing remedies assume open-loop errors accumulate uniformly over time, globally shortening horizons or averaging overlapping predictions. We show that this boundary fragility arises not from uniform drift across smooth motion regimes, which remain locally contractive, but specifically across physical contact boundaries and decision branching boundaries, where targeted interventions suffice without shortening smooth interiors. During execution, lag induces slip on curved rims while initial finger-pad compression masks unseen joint friction; bounding delayed gain before touch and probing post-compression displacement with closure withdrawal lifts asynchronous completion from 41.4% to 90.6% and cuts peak backstop force from 452.9 N to 183.6 N. Once contact exposes free versus jammed motion, cross-boundary regression collapses onto the majority route; truncating supervision on this feedback boundary with contact replanning raises flow-matching jam recovery from 35.0% to 88.3% while leaving non-branching tasks in LIBERO-SelfTest unchanged. Yet even when imitation preserves multiple routes, reinforcement post-training leaves retries repeating blocked motions by collapsing only the opening branch choice while keeping within-branch execution intact; running the pre-RL policy solely across the opening steps restores 7B VLA 3D approach coverage from 0.227 to 0.342 with full accuracy (0.675). Code and LIBERO-SelfTest are available at https://github.com/ershiyidian/libero-selftest and https://huggingface.co/datasets/esyd/libero-selftest.
