---
title: "WM-Bench: A Diagnostic Benchmark for Working Memory in Egocentric Visual Assistants"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38397"
tags: ["WM-Bench", "工作记忆", "第一视角助手"]
---

# WM-Bench: A Diagnostic Benchmark for Working Memory in Egocentric Visual Assistants

发布WM-Bench分离VLM名称上报、记忆保留、检索与使用四个环节，在101段第一视角录像上评测54种记忆策略。

[阅读原文](https://arxiv.org/abs/2611.38397)

## 内容

arXiv:2611.38397v1 Announce Type: cross
Abstract: Egocentric visual assistants must keep information about previously observed objects accessible while new observations arrive under limited working-memory capacity. An object's relevance may become clear only during a later action. A vision-language model (VLM) reports object names; working memory retains some, long-term memory retrieves older names, and a reader uses the current frame and available names to predict the next object. End-to-end accuracy cannot identify where needed information was lost.
We introduce WM-Bench, a benchmark that separates these stages using fixed VLM name streams. It evaluates 54 memory policies on 101 held-out egocentric recordings (11.55 hours), reserving future-action annotations for independent scoring and offline reference policies. Policies include conventional caches, cognitively inspired implementations, and proxies for published memory systems, with separate behavioral tests.
With seven stored names, selecting the first reported name per frame improves retention by 15.9 percentage points over the same least-recently-used cache without selection; retrieval raises availability by 20.5 points. Where the current frame's name report omits the target, a list built from future actions improves next-object prediction within three guesses by 34.7 points over an unrelated list. A deployable policy combining selective admission with recency and frequency improves by 6.0 points over first-in-first-out memory. WM-Bench distinguishes what is reported, retained, retrieved, and used. The pre-registration, CPU-replay code, cached name streams, audit materials, and reproduction instructions will be released upon acceptance.
