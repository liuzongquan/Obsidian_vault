---
title: "DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00084"
tags: ["DramaFlow", "短剧生成", "多智能体"]
---

# DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production

提出DramaFlow状态驱动多智能体短剧生产管线，专业评审好率100%。

[阅读原文](https://arxiv.org/abs/2612.00084)

## 内容

arXiv:2612.00084v1 Announce Type: cross
Abstract: Industrial short-drama production is turning to AI video generation for shorter shooting cycles, lower cost, and rapid creative iteration after script or market feedback. A release-ready episode, however, is not a collection of independent clips: existing workflows leave the production state -- who wears what, who stands where, and how the camera relates to them -- implicit in prompts, so acting drifts, adjacent shots fail to connect, and character, scene, and prop states cannot be controlled or updated once generation has started. We present DramaFlow, a state-driven multi-agent pipeline that manages this production state as an explicit, validated object rather than a side effect of prompt wording. Hierarchical long-term and short-term memories keep character identity, costume states, scene geometry, blocking, and camera history consistent and editable across shots, acts, and episodes. A ScripterModel trained on 6,600 script-to-storyboard pairs reverse-engineered from reviewer-approved production videos converts raw scripts into production-style storyboard language, and a spatial image-generation strategy renders the state into character, costume, scene, standing-layout, and transition references. Before any GPU cost is spent, a pre-generation validation module checks each proposed state transition and routes risky shots to rewrite, reference repair, variant fission, or a better-matched generator, keeping the state stable while camera language, blocking, and action vary under control. Under blinded production review by professional drama crew auditors, DramaFlow-generated episodes reach a 100% Good Rate and a 40% Perfect Rate. The deployed system architecture is dimensioned for a daily throughput of up to 10,000 short-drama episodes; a standard 60-second video costs approximately USD 10 with 30 minutes of end-to-end production time.
