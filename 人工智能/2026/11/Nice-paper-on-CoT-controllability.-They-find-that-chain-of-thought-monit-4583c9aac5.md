---
title: "Nice paper on CoT controllability.\n\nThey find that chain-of-thought monitoring depends partly on mod..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 82
published: "2026-11-02T23:27:01+08:00"
link: "https://x.com/omarsar0/status/2117277307866063107"
tags: ["CoT 可控性", "前几个token", "arXiv"]
---

# Nice paper on CoT controllability.

They find that chain-of-thought monitoring depends partly on mod...

论文发现思维链监控依赖开头几个 token 的熵塌缩，预填单 token 或禁高频开头可提升 34-41 点合规率。

[阅读原文](https://x.com/omarsar0/status/2117277307866063107)

## 内容

Nice paper on CoT controllability.  
  
They find that chain-of-thought monitoring depends partly on models being unable to control what they write in their reasoning.  
  
They traced much of that limit to the first few tokens after the opening thinking tag. Entropy collapses there, and the model falls into a few common openings.  
  
Small changes at that point restore a lot of control. Prefilling a single token raised controllability substantially. Banning frequent opening tokens and adding in-context examples raised average compliance by 34 to 41 points across models.  
  
These interventions mostly restore control over adding or restyling information. Control over leaving information out responded less consistently.  
  
The two kinds behave like separate capabilities. Across models, scores correlate within each group and mostly negatively between groups.  
  
[arxiv.org/abs/2610.40939](https://arxiv.org/abs/2610.40939)  
  
Chat with Paper: [academy.dair.ai/papers/the-fir…](https://academy.dair.ai/papers/the-first-few-tokens-matter-understanding-chain-of-thought-controllability-2610.40939)

![Tweet Image](https://pbs.twimg.com/media/HWIUfY0bAAAPuPx.png)

💬35🔄14❤️96👀8039📊51
