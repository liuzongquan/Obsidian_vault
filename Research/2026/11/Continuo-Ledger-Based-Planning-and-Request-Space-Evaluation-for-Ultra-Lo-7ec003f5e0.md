---
title: "Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37030"
tags: ["Continuo", "超长视频生成", "故事台账"]
---

# Continuo: Ledger-Based Planning and Request-Space Evaluation for Ultra-Long-Form Video Generation

Continuo用故事台账与依赖式上下文规划整部影片镜头，并提出请求空间评测，在SPE上优于多个基线。

[阅读原文](https://arxiv.org/abs/2611.37030)

## 内容

arXiv:2611.37030v1 Announce Type: cross
Abstract: Current video generation methods mostly extend one continuous video to a few minutes or plan stories of a few dozen shots. This leaves a gap in ultra-long-form video generation, where a feature film spans about a thousand shots over two hours and what one scene establishes must still hold many scenes later. We introduce Continuo, an engine that plans and checks a shot plan for an entire film. Its core is the planner, which takes the right information into context for each scene, including the id and name of every person and prop registered earlier, and consults the story ledger system: typed facts over story time, each naming the operation, rule or checked proposal that wrote it, with the checks and repairs that keep them consistent. Continuo plans each scene from only the part of the ledger it depends on, so its ledger context is selected by dependency, not recency (the whole draft request still grows $\times$1.41 over a film), and it checks every planned shot against the ledger before any frame is rendered. To measure coherence at this scale, we introduce request-space evaluation, which judges what a planner would send to the video model; it measures the plan, not the rendered film. On Scene-Pair Eval (SPE), 823 frozen questions on scene pairs from nine feature screenplays planned into 7,635 shots (198 person-designed and verified questions on objects that return in a later scene, 625 on scene pairs 20 or more scenes apart), Continuo's shot requests are answered correctly .80 of the time by a jury of three LLMs (.84 by a second judge), against at most .66 (.68) for StoryEngine, ViMax, VideoMemory and CineCrew, run plan-only through our adapters with some stages disabled, on the same planning LLM; on the object questions alone, .59 (.65) against at most .40 (.44). If request-space fidelity carries to the screen, much of what is lost between scenes is lost in the plan.
