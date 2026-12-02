---
title: "Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02456"
tags: ["InSite-Bench", "搜索Agent", "证据获取"]
---

# Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents

提出InSite-Bench，含802个任务、145个网站，评估搜索Agent证据获取与观察覆盖。

[阅读原文](https://arxiv.org/abs/2612.02456)

## 内容

arXiv:2612.02456v1 Announce Type: new
Abstract: Agentic search enables agents to discover relevant sources and acquire evidence to support reasoning, planning, and decision-making. End-to-end evaluations combine these abilities, making failures after source discovery difficult to diagnose. As such, we introduce InSite-Bench, comprising 802 tasks across 145 real-world websites. Each task specifies a starting URL and source boundary for studying evidence acquisition within a site. We measure task success across representative large language models (LLMs) and agent harnesses and inspect selected trajectories for acquisition failures. Our analysis shows that agents can reach the right resource yet fail to inspect the views or moments needed to answer the question. These findings point to evidence selection and observation coverage as practical targets for improving search agents and motivate examining acquisition behavior alongside answer quality. We will open-source the evaluation code soon. The benchmark dataset is available at https://huggingface.co/datasets/John1208/InSite-Bench.
