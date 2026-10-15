---
title: "Recommended, must-read paper on building recursive, self-improving agent harnesses for open-world ta..."
source: "elvis(@omarsar0)"
category: "综合"
score: 78
published: "2026-10-15T23:32:22+08:00"
link: "https://x.com/omarsar0/status/2110755669317976157"
tags: ["Harness^2", "递归自改进", "Agent平台"]
---

# Recommended, must-read paper on building recursive, self-improving agent harnesses for open-world ta...

KOL推荐Google关于递归agent harness的论文Harness^2，称其在多个基准上提升GLM-5与Gemini 3.5 Flash。

[阅读原文](https://x.com/omarsar0/status/2110755669317976157)

## 内容

Recommended, must-read paper on building recursive, self-improving agent harnesses for open-world tasks.

![DAIR.AI](https://pbs.twimg.com/profile_images/1643277398522187778/31dedbLo_normal.jpg)

DAIR.AI@dair\_ai

Learn to build custom harnesses, folks!  
  
Here is a highly recommended paper from Google on recursive agent harnessing.  
  
Great insights if you work on evolving your harnesses.  
  
It also offers an important discussion of recursive self-improvement and evolving harnesses for open-world tasks.  
  
They focus on improving your agent harness at test time without a verifier. This allows interesting scaling properties.  
  
Harness^2 proposes several edits to the harness for the current task, tests them against each other, and keeps the combination that works best. Lessons from those edits then update a second harness that the agent carries to future tasks.  
  
Results:  
  
It improved GLM-5 and Gemini 3.5 Flash in every configuration tested across WorkBuddy-Bench, JobBench, and LAB. Running five candidate edits in parallel adds another 2.9 to 3.9 points on WorkBuddy-Bench.  
  
ReasoningBank, a memory baseline, fell up to 6.6 points below the base harness on coding tasks in the same comparison.  
  
[arxiv.org/abs/2610.14224](https://arxiv.org/abs/2610.14224)  
  
Chat with Paper: [academy.dair.ai/papers/harness…](https://academy.dair.ai/papers/harness-2-recursive-agent-harnessing-for-an-open-world-2610.14224)

![Tweet Image](https://pbs.twimg.com/media/HUrom0racAANZ2l.jpg)

[🔗 View Quoted Tweet](https://x.com/dair_ai/status/2110755132548038788)

💬8🔄3❤️16👀2026📊9
