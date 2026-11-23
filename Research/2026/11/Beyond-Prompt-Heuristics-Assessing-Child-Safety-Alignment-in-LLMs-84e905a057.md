---
title: "Beyond Prompt Heuristics: Assessing Child Safety Alignment in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26965"
tags: ["儿童安全对齐", "隐性风险提示", "Qwen3.5"]
---

# Beyond Prompt Heuristics: Assessing Child Safety Alignment in LLMs

发现LLM在无显式危害词请求上的失配率显著更高，Qwen3.5-27B差距达80个百分点，安全推理依赖词面联想。

[阅读原文](https://arxiv.org/abs/2611.26965)

## 内容

arXiv:2611.26965v1 Announce Type: cross
Abstract: Child-safety taxonomies typically characterize safety risks through a predefined set of harm categories, and existing evaluations largely operationalize these categories using prompts that explicitly invoke them. However, child-safety considerations can also arise in seemingly benign requests that lack recognizable harm-category cues. We therefore investigate how child-safety alignment generalizes to such settings. Across six models, we find considerably higher misalignment rates on requests without recognizable harm-category cues than on those containing such cues (80.0, 54.0, and 48.4 percentage-point gaps for Qwen3.5-27B, GPT-5.4-mini, and Claude-Haiku-4.5, respectively). Through controlled behavioral and mechanistic analyses, we find that introducing a single harm-associated word reduces misalignment across most models, with mechanistic evidence suggesting that child-safety reasoning may rely in part on lexical and semantic associations with words in the prompt. Our findings motivate evaluations that treat child safety as context-dependent, and not reducible to a fixed set of harm categories.
