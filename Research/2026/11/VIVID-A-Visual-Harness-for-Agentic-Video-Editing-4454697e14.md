---
title: "VIVID: A Visual Harness for Agentic Video Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20688"
tags: ["VIVID", "视频编辑Agent", "Codex"]
---

# VIVID: A Visual Harness for Agentic Video Editing

提出VIVID视觉工具集，让Codex等编码Agent无需额外训练即可完成视频编辑，AgenticVBench平均分提升20.2个百分点。

[阅读原文](https://arxiv.org/abs/2611.20688)

## 内容

arXiv:2611.20688v1 Announce Type: cross
Abstract: Video editing requires agents to make editing decisions grounded in audiovisual observations and precise temporal localization, and to evaluate their effects in rendered outputs. General-purpose coding agents possess strong comprehension, reasoning, and code execution capabilities, while media interaction and evidence management mechanisms tailored to video tasks can further unlock their editing potential. We introduce VIVID, a visual harness that supports multiple native coding agents in video post-production without additional model training. VIVID provides tools for on-demand video inspection, audio analysis, and transcription, and preserves observations alongside their corresponding media versions and temporal coordinates. Agents can actively retrieve these observations as they reason, perform edits using their native coding and shell tools, and inspect rendered outputs to guide subsequent revisions. On AgenticVBench, comprising 100 tasks across Assembly, Repair, Sequencing, and Repurpose, Codex with VIVID achieves an average score of 58.6%, an improvement of 20.2 percentage points over native Codex. The same harness also integrates with Claude Code and OpenCode, achieving average scores of 55.1% and 37.1%, respectively, both substantially exceeding their native baselines. These results highlight VIVID's potential as a reusable visual harness for extending the capabilities of general-purpose coding agents to video editing.
