---
title: "Banger paper from Google on self-improving agent harnesses.\n\n(bookmark it)\n\nIt addresses common issu..."
source: "elvis(@omarsar0)"
category: "综合"
score: 83
published: "2026-11-19T22:18:02+08:00"
link: "https://x.com/omarsar0/status/2123420538030957015"
tags: ["GUARD", "自改进Agent", "自我进化"]
---

# Banger paper from Google on self-improving agent harnesses.

(bookmark it)

It addresses common issu...

Google论文提出GUARD，冻结基座模型让Agent自改提示词、技能与记忆，43项SDK任务达80.8%准确率并降54.5%token。

[阅读原文](https://x.com/omarsar0/status/2123420538030957015)

## 内容

Banger paper from Google on self-improving agent harnesses.  
  
(bookmark it)  
  
It addresses common issues in self-improving agent harnesses like local overfitting, catastrophic forgetting, and memory pollution.  
  
They propose GUARD, which keeps the base model frozen and lets the agent edit its own prompts, skills, tool rules, and memory. An edit is accepted only when its gains outweigh the behaviors it breaks.  
  
- On 43 hosted SDK tasks, GUARD reached 80.80% accuracy, 8.89 points over the starting harness (p = 0.008).  
- It beat Meta-Harness by 6.28 points and used 54.5% fewer tokens per task.  
- On procedural memory tasks, it led update correctness at 90.1% with zero memory pollution. Aggressive rewriters scored similarly and tripled pollution.  
  
How does it know what broke? Each task is split into self-checks before execution. Every round grades trajectories against them, pins rules the agent already handles, and ranks newly broken behaviors first. At test time, one frozen harness runs in a single pass.  
  
[arxiv.org/abs/2611.23476](https://arxiv.org/abs/2611.23476)  
  
Chat with Paper: [academy.dair.ai/papers/guard-s…](https://academy.dair.ai/papers/guard-stabilizing-recursive-self-improvement-with-regret-guidance-2611.23476)

![Tweet Image](https://pbs.twimg.com/media/HXfnubNaUAAUbAH.jpg)

💬9🔄4❤️19👀1629📊14
