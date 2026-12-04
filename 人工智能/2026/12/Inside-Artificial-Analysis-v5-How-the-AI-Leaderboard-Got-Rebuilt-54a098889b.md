---
title: "Inside Artificial Analysis v5: How the AI Leaderboard Got Rebuilt"
source: "Latent Space"
category: "人工智能"
score: 80
published: "2026-12-05T02:24:42+08:00"
link: "https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/"
tags: ["AA v5", "智能指数", "Tokedex"]
---

# Inside Artificial Analysis v5: How the AI Leaderboard Got Rebuilt

Latent Space访谈Artificial Analysis两位联创，解析Intelligence Index v5改版：60%权重来自私有或留出测试集，并推出开源token路由网关Tokedex。

[阅读原文](https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/)

## 内容

When we [first had Artificial Analysis on](https://latent.space/p/artificialanalysis/), we talked about how a side project in Sydney became a leaderboard that engineers check every time a new model drops. For the return visit, we asked cofounders [Micah Hill-Smith (@micahhsmith)](https://x.com/micahhsmith) and [George Cameron (@georgecameron)](https://x.com/georgecameron) what happens once the labs are training against the same public tests everyone uses to judge progress.

In [Intelligence Index v5](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5), 60% of the weight comes from evaluations with private test sets or held-out answers. Coding, science, knowledge work, and general capability each get an equal share. We walk through the redesign, including what the team can show publicly while keeping the actual scoring tasks private.

The best way to see how much the test matters is to watch an agent build an investment-committee deck. In one AA-Briefcase run, the agent spent roughly two hours and took hundreds of steps through a data room before there was a deck to grade. You can price the tokens up front. The number of turns, how much context gets reused, and whether the resulting deck is any good are what make it a useful comparison.

**New since recording.** Artificial Analysis launched [Tokedex](https://tokedex.artificialanalysis.ai/), an open-source token router and gateway. You can set a quality floor using their benchmark scores and route to the lowest-cost eligible model. It’s a concrete way to use the tradeoffs we discuss in the episode.

If you can watch, [see the annotated episode on YouTube](https://www.youtube.com/watch?v=fJ9ikum0zaA) for the cost breakdown, the investment deck and the robot-arm demo.

**In the episode**

* Why cheaper tokens can make for a more expensive agent run
* What a single Intelligence Index score hides
* How to publish examples while keeping scoring tasks private
* When more reasoning buys a better answer
* Why the harness matters when comparing two models
* How AA-Briefcase grades an investment-committee deck
* Why Artificial Analysis keeps training data sales out of its benchmarking business
* What changes when a physics benchmark lets models run code
* When you want 20, 200 or 2,000 tokens per second
* How to benchmark models on your own workload
* What it takes for a model to write “Hello World” with a real robot arm

**Sponsored by Deepgram**

[Deepgram. Context is everything.](https://deepgram.com/contextiseverything)

**Chapters**

0:00 Introduction  
1:48 Deepgram  
3:33 Cold open  
4:25 The cost of a task  
11:14 Inside the index  
15:22 Model personality  
25:01 Private test sets  
30:03 Training to the test  
38:33 Reasoning effort  
44:11 Reference harnesses  
50:02 Gateways & budgets  
58:33 Briefcase  
1:05:10 Evaluator independence  
1:08:13 Building index v5  
1:23:33 Progress over time  
1:30:59 The cost frontier  
1:37:43 Decision models  
1:46:03 Custom evals  
1:54:13 Robotics  
2:01:18 What to measure next
