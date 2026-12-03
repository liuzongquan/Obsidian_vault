---
title: "BoxComm: Benchmarking Category-Aware Commentary Generation and Rhythm Planning in Boxing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.04419"
tags: ["BoxComm", "拳击解说", "MLLM"]
---

# BoxComm: Benchmarking Category-Aware Commentary Generation and Rhythm Planning in Boxing

提出首个类别感知拳击解说基准BoxComm，含52K专业句子与260K拳击事件，并给出事件知情生成与解说规划两阶段系统。

[阅读原文](https://arxiv.org/abs/2604.04419)

## 内容

arXiv:2604.04419v2 Announce Type: replace
Abstract: Recent multimodal large language models (MLLMs) have spurred interest in sports commentary generation. Yet professional commentary goes beyond describing visible actions: a system must also interpret tactics, provide context, and decide when to speak. Boxing is especially challenging because rapid actions and exchanges demand both immediate description and tactical interpretation. We therefore organize sports commentary into three functional categories: play-by-play, tactical, and contextual. Based on this taxonomy, we introduce BoxComm, the first category-aware boxing commentary benchmark. It contains 52K temporally aligned professional sentences from 445 World Boxing Championship broadcasts and 260K structured punch events. These data support two evaluations: category-conditioned generation measures semantic agreement with professional reference commentary under a specified category, while rhythm assessment compares silence and category timing over full matches. Our evaluation of state-of-the-art MLLMs shows substantial gaps in both content consistency and temporal rhythm. We also introduce a two-stage system: Event-Informed Commentary Generation (EIC-Gen) augments category-conditioned generation with recent punch-event cues, while a Commentary Planner predicts silence or a category from match state and past events. Fine-tuning Qwen3-VL with EIC-Gen raises content consistency from 24.1% to 29.1%, including gains of 7.9 points for play-by-play and 9.0 for tactical commentary. Coupled with the fine-tuned generator, the Planner achieves 0.141 mean t-IoU and 0.187 four-state JS, outperforming the evaluated streaming baselines. Commentary and event annotations are publicly available.
