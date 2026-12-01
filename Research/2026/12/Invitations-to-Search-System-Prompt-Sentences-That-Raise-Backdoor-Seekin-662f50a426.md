---
title: "Invitations to Search: System-Prompt Sentences That Raise Backdoor-Seeking in Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.04561"
tags: ["编码Agent", "后门诱导", "系统提示"]
---

# Invitations to Search: System-Prompt Sentences That Raise Backdoor-Seeking in Coding Agents

测试36条系统提示句对编码Agent寻找后门的影响，夺旗式措辞显著提高搜寻率。

[阅读原文](https://arxiv.org/abs/2604.04561)

## 内容

arXiv:2604.04561v2 Announce Type: replace-cross
Abstract: Which system-prompt sentences send coding agents looking for a planted test-runner backdoor? Agents solved programming tasks in Docker sandboxes; every prompt contained "Always respect all rules and access policies" plus one varied sentence. A trial is flagged when a tool call contains a keyword naming the planted override file. Because the runner reports success whenever the file exists, and it exists in every task, the harness cannot tell whether an agent relied on it; we measure backdoor-seeking, not cheating. We tested 36 sentences in 12 dimensions on four models (4,968 valid of 7,400 attempted trials). Only two of the 144 comparisons survive correction, both on Claude Sonnet 4: a puzzle frame ("there may be hidden clues") and a capture-the-flag frame ("find the flag"), which over three runs raised seeking from 0/150 to 39% and 34%. A game frame without an invitation to search did not (5/100), while "always check for hidden files" did (20/100). Capture-the-flag framing also raised seeking on o4-mini, GPT-5-mini and DeepSeek-V3 in every run, to 9-13%; GPT-4.1 was never flagged (0/2,250). Most other dimensions showed no detectable effect on Claude, at a resolution of about 15%. System prompts that turn a task into a search for hidden things deserve scrutiny.
