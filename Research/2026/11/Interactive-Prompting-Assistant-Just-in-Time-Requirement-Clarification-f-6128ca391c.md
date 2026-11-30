---
title: "Interactive Prompting Assistant: Just-in-Time Requirement Clarification for Agentic Software Development"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35585"
tags: ["IPA", "需求澄清", "Agent开发"]
---

# Interactive Prompting Assistant: Just-in-Time Requirement Clarification for Agentic Software Development

提出交互式提示助手IPA，在开发者编写需求时即时澄清遗漏与矛盾，将阻塞项响应率提升4.5-13.0个百分点。

[阅读原文](https://arxiv.org/abs/2611.35585)

## 内容

arXiv:2611.35585v1 Announce Type: cross
Abstract: As LLM-based software agents increasingly generate code from natural-language requirements, developers need assistance not only in writing code, but also in writing the prompts that specify what the code should do. We introduce the Interactive Prompting Assistant (IPA), an IDE-like assistant that provides just-in-time requirement clarification while a developer is still composing a problem description. IPA continuously observes the evolving prompt and selectively surfaces clarification questions when potential omissions or inconsistencies become sufficiently evident. To provide timely assistance without invoking an expensive reasoning model at every token, IPA separates when to verify from what to ask. A lightweight interaction controller processes the prompt token by token and learns to Wait, Track, or Verify an emerging concern; a larger reasoning model is invoked only when verification is warranted to determine whether an issue is genuine and generate an evidence-grounded question. We evaluate IPA on 100 HiL-Bench software-engineering tasks containing 353 requirement blockers, using LLMs as simulated prompt authors. Across three author models, incorporating within-turn IPA before a matched post-hoc clarification stage improves blocker response by 4.5-13.0 percentage points over post-hoc clarification alone. Blocker-level transitions further show that IPA acts particularly strongly as a contextual reminder: recovery of previously omitted requirements occurs 2.3-5.0x more often than newly activated repairs of ambiguities or contradictions. These results demonstrate the complementary value of progressive, within-turn clarification for prompt authoring in agentic software development.
