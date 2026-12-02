---
title: "The bitter lesson comes to agent harnesses? Interesting paper from Microsoft."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-12-02T23:59:15+08:00"
link: "https://x.com/omarsar0/status/2128157052258107624"
tags: ["Freehand", "Agent Harness", "Bitter Lesson"]
---

# The bitter lesson comes to agent harnesses? Interesting paper from Microsoft.

微软论文提出极简Agent框架Freehand，在11项设置上平均高5.1分、成本低49%，论文编号arXiv 2612.02442。

[阅读原文](https://x.com/omarsar0/status/2128157052258107624)

## 内容

The bitter lesson comes to agent harnesses? Interesting paper from Microsoft.

![DAIR.AI](https://pbs.twimg.com/profile_images/1643277398522187778/31dedbLo_normal.jpg)

DAIR.AI@dair\_ai

Intriguing paper from Microsoft.  
  
(bookmark it)  
  
They look closely at how much an agent harness should decide on the model's behalf. With frontier models, the answer is very little.  
  
Don't underestimate the power of a minimal agent harness.  
  
Freehand gives the model a shell, its own memory, and a cost meter. The model decides everything else, including its workflow, its timeouts, and what to keep in context.  
  
With frontier models, Freehand beats each model's own harness (Codex, Claude Code, and Gemini CLI) in all 11 settings. It scores 5.1 points higher on average at 49% lower cost, and the other harnesses take 17-62% longer on the same tasks.  
  
There is no fixed prompt workflow, tool suite, or compaction threshold. Every one of those presets is a decision made before the model sees the task.  
  
With lower-tier models, the first-party harnesses win again. So the right amount of scaffolding depends on the model you run.  
  
[arxiv.org/abs/2612.02442](https://arxiv.org/abs/2612.02442)  
  
Chat with Paper: [academy.dair.ai/papers/freehan…](https://academy.dair.ai/papers/freehand-the-bitter-lesson-comes-to-agent-harnesses-2612.02442)

![Tweet Image](https://pbs.twimg.com/media/HYizunmaUAA6N2k.jpg)

[🔗 View Quoted Tweet](https://x.com/dair_ai/status/2128148440840544678)

💬9🔄0❤️14👀1938📊8
