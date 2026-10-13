---
title: "Learn to build custom harnesses, folks!\n\nHere is an impressive paper showing the impact of a good cu..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-10-14T03:00:37+08:00"
link: "https://x.com/omarsar0/status/2110083302728323346"
tags: ["LongHarness", "GLM-5.3-Flash", "OfficeQA"]
---

# Learn to build custom harnesses, folks!

Here is an impressive paper showing the impact of a good cu...

论文 LongHarness 以状态化证据管理让 GLM-5.3-Flash 长上下文准确率从 4.4% 升至 61.1%。

[阅读原文](https://x.com/omarsar0/status/2110083302728323346)

## 内容

Learn to build custom harnesses, folks!  
  
Here is an impressive paper showing the impact of a good custom harness on long-context work.  
  
GLM-5.3-Flash goes from 4.4% to 61.1% exact match on OfficeQA Pro V2 with the same model.  
  
The authors report that the gain comes from the harness.  
  
The model-agnostic harness name is LongHarness, built for corpora of 100M tokens and more.  
  
Why it works:  
  
Standard agent harnesses keep evidence and conclusions mixed into one growing chat history. Retrieval keeps expanding without closing the actual gap, and corrections stop reaching the answer.  
  
LongHarness stores both as explicit state. Open conclusions decide what to retrieve next, and each new piece of evidence confirms or revises the conclusions that asked for it.  
  
On the same benchmark, it beats Claude Code by 12.1 points on V1 and Codex by 18.9 points on V2.  
  
[arxiv.org/abs/2610.13075](https://arxiv.org/abs/2610.13075)  
  
Chat with Paper: [academy.dair.ai/papers/longhar…](https://academy.dair.ai/papers/longharness-advancing-agentic-reasoning-over-100m-token-corpora-via-stateful-evi-2610.13075)

![Tweet Image](https://pbs.twimg.com/media/HUiFlJcacAATX2J.jpg)

💬11🔄1❤️27👀2036📊15
