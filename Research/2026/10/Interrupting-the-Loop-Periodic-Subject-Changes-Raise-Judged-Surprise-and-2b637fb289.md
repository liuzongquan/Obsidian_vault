---
title: "Interrupting the Loop: Periodic Subject Changes Raise Judged Surprise and Connection in Base Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.19893"
tags: ["生成循环", "主题切换", "LLM评审"]
---

# Interrupting the Loop: Periodic Subject Changes Raise Judged Surprise and Connection in Base Language Models

拆解基础模型生成循环，发现每隔数百token注入新主题可将评审的惊喜与关联评分提升1.2-1.4点。

[阅读原文](https://arxiv.org/abs/2608.19893)

## 内容

arXiv:2608.19893v2 Announce Type: replace
Abstract: Where does the novelty a base language model produces with no task come from, and what can an LLM judge of a long stream actually see? We dismantle a cognitively inspired generation loop over 24 conditions on three base models. Most of its effect lives in one operation: a new subject injected every few hundred tokens (an interruption) into a stream whose literal repetition is damped (habituation). We judge windows of generated text only, with the premise as the unit (n=10) and a judge measured for repeatability, against a second judge family and human readers. Under that protocol the interruption raises judged surprise by 1.2 to 1.4 points and connection by 0.7 to 0.9 over habituation alone. A connective that asks for continuity hurts; a bare paragraph break adds nothing detectable; a reset context does at least as well as a kept one; and a pre-registered replication on new premises confirms the primary contrast. Three things the window judge could not see changed the first version of this study. The judge scores the experimenter's injected sentence as the model's own. A fixed rotation of injected sentences makes the model replay its own earlier segments (65-80% of post-interruption windows at periods 150-300 are mostly verbatim replay), and the judge scores the replay as surprise and, above all, as connection; at period 300 the source of 62% of windows lies beyond the judge's 600-token horizon. And the local gains do not compose: no arm produces an integrated document. The salience monitor, the in-loop judge, memory across interruptions and a gated Review add nothing. On a problem with a verifier (online bin packing), the interruption multiplies valid, distinct candidate heuristics three- to fourfold without raising the quality of the best. We report an evaluation protocol for long generation and a characterization of a simple intervention, not a mechanism of creativity.
