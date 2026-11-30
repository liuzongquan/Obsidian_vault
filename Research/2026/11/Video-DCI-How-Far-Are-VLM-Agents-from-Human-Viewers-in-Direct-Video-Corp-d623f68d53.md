---
title: "Video-DCI: How Far Are VLM Agents from Human Viewers in Direct Video Corpus Interaction?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09951"
tags: ["Video-DCI", "VLM Agent", "视频语料交互"]
---

# Video-DCI: How Far Are VLM Agents from Human Viewers in Direct Video Corpus Interaction?

提出直接视频语料交互基准与人类-智能体对照协议，揭示VLM智能体在证据定位与引用上的差距。

[阅读原文](https://arxiv.org/abs/2611.09951)

## 内容

arXiv:2611.09951v2 Announce Type: replace
Abstract: Humans answer complex visual questions by inspecting short moments, updating what they know, and redirecting attention toward missing evidence. Existing video benchmarks, however, often provide the relevant video, evaluate only final answers or isolated localization, or permit textual shortcuts, leaving multi-round visual evidence seeking underexplored. We introduce Video-DCI, a diagnostic benchmark and functionally matched human-agent protocol for Direct Video Corpus Interaction. It comprises DCI-Loc for temporal evidence localization and DCI-QA for end-to-end discovery, retention, and composition of cross-video evidence. In DCI-QA, videos within each pool are topically related, and 75% of the answers require hidden temporal evidence from multiple videos. Given only the question and video pool, humans and agents iteratively inspect bounded local windows, retain supporting evidence, and answer with cited temporal spans. Human trajectories provide reference curves for evidence acquisition and use across rounds. Experiments reveal a consistent retrieval-to-grounding gap. On DCI-Loc, frontier VLMs often retrieve and expose the reference moment, yet convert far less of this exposure into precise final citations than the human reference. On DCI-QA, the loss begins earlier and compounds across videos. Ablation studies further confirm that iterative search outperforms one-shot retrieval. Multi-round search is therefore necessary but insufficient: current agents accumulate candidates and observations more readily than precise, jointly sufficient evidence. The benchmark is available at https://huggingface.co/datasets/fireflyang/multi-video-bench-human400.
