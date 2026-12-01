---
title: "We need to evaluate handoff-readiness in alignment research"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 76
published: "2026-12-01T10:17:45+08:00"
link: "https://www.lesswrong.com/posts/9EXkKZXqxusFjE2RP/we-need-to-evaluate-handoff-readiness-in-alignment-research"
tags: ["对齐研究", "handoff-readiness", "AI安全评估"]
---

# We need to evaluate handoff-readiness in alignment research

文章提出需要handoff-readiness评估，衡量AI自主开展对齐研究的能力现状。

[阅读原文](https://www.lesswrong.com/posts/9EXkKZXqxusFjE2RP/we-need-to-evaluate-handoff-readiness-in-alignment-research)

## 内容

We have no evaluation that tells us how good AIs are at AI safety research, and thus how close we are to being able to hand off alignment research to AIs. We need *handoff-readiness evaluations* (HREs) to figure out whether we are making progress towards the only major plan to solve alignment.

## What can AIs do in alignment research?

“Alignment research” sounds exotic, but it is not so different from AI research. It involves posing important questions, training a model to answer that question, running experiments on that model, measuring some elements of its behavior, and interpreting those results. The question for an HRE is whether AI systems are capable of doing this research autonomously.

AI safety researchers have tested AI on parts of this whole. For example, in April, Anthropic [tested](https://www.anthropic.com/research/automated-alignment-researchers) Opus 4.6’s ability to teach a weak model to supervise a stronger model, which is a key task in aligning stronger-than-human models; they found that agents outperformed humans on this task. There is even an evaluation for whether AIs can propose useful and interesting alignment research ideas, where models currently perform [worse](https://assets.claude.com/dd5feddcb3b7d20aadda6af4093ac1fb0c9d419e.pdf) than humans.

The only example of vaguely end-to-end automated alignment research I’m aware of comes from Redwood's [report](https://www.lesswrong.com/posts/fPWP4rHPLqKKHKe6B/reward-laundering-llms-can-gain-unintended-behaviors-by) that was produced by an automated research scaffold – a human came up with the research question and some of the design, but other parts of the design and implementation were done by AI. They noted in their report that the execution was “quality execution of a well-specified idea”, but nothing new.

This is a good start. But if we want to hand off alignment research to the machines, we're going to need something better than competent execution or high performance on individual tasks. We need to understand how good AIs are at the entire process of alignment research.

## Alignment Automation Reports

The best model for a handoff-readiness eval comes from Epoch AI. In October, they launched [Epoch Automation Reports](https://epoch.ai/benchmarks/epoch-automation-reports), a benchmark built from their own work: making graphics, writing short research articles, building data tools, researching AI data centers, etc. Each model gets roughly the context a new hire would, and Epoch staff grade the outputs against the standards they hold their own work to.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/aa823097e35be0ef2acbeeb660e6c0081b600a248073e77031ad463ea276ab6f/eqmpkjsumsuguq0ixhkm)

A key feature of this design is that grading is manual. As a result, the tasks can be much fuzzier and open-ended than if the answers needed to be objective and gradable by an AI judge. This allows the tasks to be more representative of the messiness of an organization’s full workflow, and it allows people to quantify their judgments rather than outsourcing it to AI graders.

What could an HRE look like? Ideally, an AI safety research organization would throw challenging open-ended research tasks at a model, covering the whole alignment research process from design to implementation. Their researchers would grade its output on a scale of 1 to 10, to capture – how capable do they think this model is of doing alignment research end-to-end? Run on every new frontier model, that score would tell us how close each organization is to being able to hand off its research, and how fast that gap is closing.

A 1-10 scale and a few research tasks is the dumbest possible approach to measuring handoff-readiness, and I’m sure there are better ways. But we need to measure handoff-readiness *somehow*, or else we are flying completely blind on the only technical solution that people are interested in.

## This is only the first step

HREs are only one of the checkpoints we need along the way to automating alignment research. There are other barriers to handoff – for example, we could be concerned that misaligned AIs could smuggle their values into future AIs with alignment techniques. (Relatedly, OpenAI [found](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/) GPT-6 Astra strategically underperforming on safety research.) If we hand off alignment research, we'll have to design and implement countermeasures for that. But I’m pointing out that we don't even have a way to track the more basic condition – that AIs should be *capable* of doing alignment research.

This could be the most important measure in technical AI safety research, and we just don't have it. If you work in alignment research, you should make a handoff-readiness evaluation!

  
  
[Discuss](https://www.lesswrong.com/posts/9EXkKZXqxusFjE2RP/we-need-to-evaluate-handoff-readiness-in-alignment-research#comments)
