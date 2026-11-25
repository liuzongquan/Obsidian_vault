---
title: "VMSA: Video Memory Skill Agent for Long Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27381"
tags: ["VMSA", "长视频理解", "记忆技能"]
---

# VMSA: Video Memory Skill Agent for Long Video Understanding

提出VMSA长视频记忆智能体，构建三类记忆与技能库，周级视频基准领先9.4%。

[阅读原文](https://arxiv.org/abs/2611.27381)

## 内容

arXiv:2611.27381v2 Announce Type: replace-cross
Abstract: Long-video question answering requires retrieving and integrating relevant evidence from videos spanning hours or even days. Recent agentic approaches organize video information into external memories and iteratively retrieve evidence to answer questions. However, effective retrieval and reasoning remain challenging, as agents must determine what information to search for, which memory sources to access, and how to connect evidence across distant temporal intervals. To address these challenges, we propose Video Memory Skill Agent (VMSA), a framework that jointly designs structured video memories and memory skills for long-video understanding. VMSA constructs three complementary memory components. Segment Caption Memory and Entity Event Memory serve as searchable evidence sources, while Entity-Aware Episode Memory provides broad yet detailed video context to guide evidence retrieval and reasoning. To further support effective memory utilization, VMSA induces memory skills from successful agent trajectories, incrementally refining or extending a compact skill library to guide iterative evidence retrieval, reasoning, and verification. Across seven long-video question-answering benchmarks, VMSA achieves the highest accuracy on all three week-long egocentric benchmarks, outperforming the strongest baseline by up to 9.4% on Ego-R1 Bench, and the best or competitive performance on four additional benchmarks. Ablation studies further demonstrate the contributions of all three memory components and memory skills, with memory skills also improving temporal evidence localization.
