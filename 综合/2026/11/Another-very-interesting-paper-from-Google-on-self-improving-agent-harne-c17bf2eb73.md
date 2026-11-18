---
title: "Another very interesting paper from Google on self-improving agent harnesses.\n\n(bookmark it)\n\nThey l..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-11-18T23:34:02+08:00"
link: "https://x.com/omarsar0/status/2123077276350976396"
tags: ["自改进Harness", "SWE-bench", "Gemini 3.8"]
---

# Another very interesting paper from Google on self-improving agent harnesses.

(bookmark it)

They l...

博主解读谷歌论文：门控式改写 Agent harness 在 SWE-bench Lite 达 40%，token 消耗约为全量重写的十分之一。

[阅读原文](https://x.com/omarsar0/status/2123077276350976396)

## 内容

Another very interesting paper from Google on self-improving agent harnesses.  
  
(bookmark it)  
  
They let an optimizer rewrite the harness around a frozen Gemini 3.8 Flash on SWE-bench Lite and compared three approaches.  
  
- A prompt rule file lowered held-out accuracy from 5.0% to 2.5%.  
- A full rewrite of the harness reached 42.5% at 451.6k tokens per task.  
- Gated edits to one module at a time reached 40.0% at 46.7k tokens per task.  
  
The gated version splits the harness into four parts (context, control, tools, and verification). Each round it patches one part, checks the patch on held-out tasks under a token cap, and deploys it only if it passes.  
  
The gated harness also transferred to Gemini 4 Argon with no new search, solving 37.5% against 30.0% for the full rewrite. The test set is small (40 held-out issues), so treat the numbers as directional.  
  
The paper also lists failure modes to guard against when a harness edits itself, including prompt bloat, benchmark gaming, and evaluator tampering.  
  
[arxiv.org/abs/2611.22299](https://arxiv.org/abs/2611.22299)  
  
Chat with Paper: [academy.dair.ai/papers/harness…](https://academy.dair.ai/papers/harnesses-that-improve-themselves-a-unifying-framework-for-self-improving-agent-2611.22299)

![Tweet Image](https://pbs.twimg.com/media/HXavh-ybIAAIswD.png)

💬22🔄6❤️30👀2836📊27
