---
title: "No Reset: Evaluating and Training Persistent Agents on Task Sequences"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41417"
tags: ["Seq-RL", "持久Agent", "GAIA2"]
---

# No Reset: Evaluating and Training Persistent Agents on Task Sequences

构建GAIA2与SWE-Bench Pro序列版，发现Opus 4.6与GPT-5.4保持基线而DeepSeek v4 Pro平均掉5.9点，并提出Seq-RL。

[阅读原文](https://arxiv.org/abs/2611.41417)

## 内容

arXiv:2611.41417v1 Announce Type: new
Abstract: AI agents are typically evaluated one task at a time, yet deployed agents work through task after task in persistent sessions where conversation history, memory, and files carry over. We build sequential versions of GAIA2 and SWE-Bench Pro in which agents solve up to 40 tasks in a single session, with tasks and graders unchanged. Task success then depends on the model: Opus 4.6 and GPT-5.4 stay near their independent baselines, whereas DeepSeek v4 Pro loses 5.9 percentage points on average. Behavior changes for every model, with up to 60% fewer output tokens and less exploration. Agents reuse scripts and knowledge from earlier tasks, but they also carry unchecked assumptions into later ones. We introduce Sequential RL (Seq-RL), which trains agents inside persistent sessions, where the same tasks yield a much stronger training signal than in isolation. Trained only on GAIA2-style data, Seq-RL narrows the sequential gaps on both GAIA2 splits and outperforms single-task RL trained on the same data. On SWE-Bench Pro, a domain and harness it never saw in training, it reduces the gap to 6.0 percentage points, against 21.9 for single-task RL. Managing accumulated experience is a distinct capability from solving isolated tasks, and training without resets directly improves it.
