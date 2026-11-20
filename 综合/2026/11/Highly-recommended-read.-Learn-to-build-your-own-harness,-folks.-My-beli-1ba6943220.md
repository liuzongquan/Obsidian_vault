---
title: "Highly recommended read. Learn to build your own harness, folks. \n\nMy belief—and that of many fully ..."
source: "elvis(@omarsar0)"
category: "综合"
score: 78
published: "2026-11-21T03:38:10+08:00"
link: "https://x.com/omarsar0/status/2123863490800828830"
tags: ["LM Harness", "组合泛化", "后训练"]
---

# Highly recommended read. Learn to build your own harness, folks. 

My belief—and that of many fully ...

研究者推荐论文《LM Harnesses are Compositional Generalizers》，讨论harness抽象如何让模型在任务长度、策略与递归深度上泛化。

[阅读原文](https://x.com/omarsar0/status/2123863490800828830)

## 内容

Highly recommended read. Learn to build your own harness, folks.   
  
My belief—and that of many fully AI-native builders and companies—is that harnesses remain largely underexplored.  
  
Research shows a huge edge in custom harnesses.  
  
But little is known about why.  
  
Alex and colleagues have been exploring this direction and have noted that harnesses can act as compositional generalizers.   
  
In other words, harnesses can push LLMs further (with stronger generalization effects) through existing LLM capabilities.   
  
Harnesses like RLMs are a good recent example, with abstractions that unlock this.  
  
I have recently started seeing success in post-training used to co-evolve harnesses and models. I think this could explain why this is happening, but more research is needed to understand this better.   
  
I have experienced this with a variant of dynamic workflows I have implemented in my meta harness.

![alex zhang](https://pbs.twimg.com/profile_images/1985433557448216576/qwc8NvJ9_normal.jpg)

alex zhang@a1zhang

Harnesses used to be a crutch for weak LLMs. In 2026 and onward, with stronger models, harnesses now offer a mechanism for composing an LLM’s existing and new capabilities to generalize well beyond their training environments.  
  
In our new paper, LM Harnesses are Compositional Generalizers, we explore how various harness abstractions enable LM systems to generalize over task length, task strategies, recursive task depth, and more through composing existing LLM capabilities. These abstractions provide a means for more data-efficient training, especially over long tasks, by keeping trajectories locally in-distribution (LID) — i.e., shaping all individual LLM calls to be in-distribution.  
  
For tasks that take a very long time to roll out, this implies that we can even perform surrogate harness training, meaning we train an individual LLM call instead of doing the very long harness rollout, using purely synthetic tasks, with fake tool calls + sub-agents!  
  
A common idea floating around is that LLMs will absorb harnesses and make them obsolete. We disagree, and argue that we haven’t sufficiently explored what harnesses can provide.  
  
The full paper, logs, codebase, and data are available: [alphaxiv.org/abs/2611.harne…](https://www.alphaxiv.org/abs/2611.harness-cg)  
  
w/ [@SOURADIPCHAKR18](https://x.com/SOURADIPCHAKR18)[@lateinteraction](https://x.com/lateinteraction)

[🔗 View Quoted Tweet](https://x.com/a1zhang/status/2123774098241147225)

💬7🔄3❤️18👀1784📊9
