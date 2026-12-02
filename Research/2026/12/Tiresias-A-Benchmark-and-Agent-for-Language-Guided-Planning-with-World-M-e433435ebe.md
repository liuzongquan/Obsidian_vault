---
title: "Tiresias: A Benchmark and Agent for Language-Guided Planning with World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10392"
tags: ["Tiresias", "世界模型", "语言引导规划"]
---

# Tiresias: A Benchmark and Agent for Language-Guided Planning with World Models

提出Tiresias基准与Agent，统一15个数据集实现语言引导世界模型规划。

[阅读原文](https://arxiv.org/abs/2611.10392)

## 内容

arXiv:2611.10392v2 Announce Type: replace
Abstract: World models enable planning through internal simulation, while natural language provides intuitive task specification. Yet, language-conditioned world modeling remains fragmented across domains with disparate action spaces, datasets, and evaluation protocols. We present Tiresias, a framework towards language-guided planning with world models that comprises a shared task, a benchmark, and a reference agent. The task, language-conditioned world modeling, maps an initial agent-view observation and a language instruction to an action sequence that fulfills the instruction. The benchmark, Tiresias-Bench, integrates 15 datasets across navigation, robotics, 3D gaming, and driving under a shared action interface and evaluation protocol, pairing 142,987 episodes with 428,961 instructions in three styles. The agent, Tiresias-Agent, plans via selective imagination: a language-conditioned diffusion policy proposes candidate trajectories, a trajectory ranker shortlists them, a video-pretrained world model imagines the visual consequences of the shortlist, and a visual ranker scores these rollouts; trajectory and visual scores jointly select the final plan. On Tiresias-Bench, Tiresias-Agent attains overall scores of 63 and 51 on the seen and unseen validation splits, improving over the strongest baseline by 9 points on each. Together, Tiresias-Bench and Tiresias-Agent provide a unified evaluation setting and a strong starting point for language-guided planning with world models.
