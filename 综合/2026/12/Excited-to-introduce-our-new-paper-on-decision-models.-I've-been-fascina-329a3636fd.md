---
title: "Excited to introduce our new paper on decision models.\n\nI've been fascinated by the rapid adoption a..."
source: "elvis(@omarsar0)"
category: "综合"
score: 85
published: "2026-12-02T23:12:01+08:00"
link: "https://x.com/omarsar0/status/2128145167756697732"
tags: ["决策模型", "Qwen3-0.6B", "DecideBench"]
---

# Excited to introduce our new paper on decision models.

I've been fascinated by the rapid adoption a...

新论文在统一设置下对比决策模型架构，发现backbone决定性能、0.5M参数head媲美27M，27B模型在DecideBench达90%。

[阅读原文](https://x.com/omarsar0/status/2128145167756697732)

## 内容

Excited to introduce our new paper on decision models.  
  
I've been fascinated by the rapid adoption and widespread application of decision models like Jev. But we still know little about how to build them efficiently.  
  
In collaboration with [@RitvikRastogi19](https://x.com/RitvikRastogi19), we compare decision model architectures and training recipes in a single controlled setup to see what works— and what doesn't.  
  
We found that the head barely matters. The backbone matters most.  
  
Decision models read a text and answer structured questions about it (yes/no checks, choices among options, graded scores) with a small readout on top of a language model.  
  
We trained five published readouts on the same backbone, the same 15 public English sources, and the same recipe. On Qwen3-0.6B, all five fall between 81.3% and 82.0% in-domain.  
  
We were impressed to see that a 0.5M-parameter cosine head matches a 27M-parameter head at half its inference time.  
  
Asking all of a text's questions in one prompt matches one prompt per question in accuracy, with 1.6x faster inference and 2.5x faster training.  
  
Moving from Qwen3-0.6B to Qwen3-4B adds 4 points in-domain and 11 points on held-out sources. Base, instruct, and thinking checkpoints of the same model tie.  
  
A 27B model built on these findings reaches 90.0% on DecideBench.  
  
Our takeaway: if you build decision models, spend your effort on the backbone and keep the head minimal. We will keep exploring decision models, so reach out if you have questions.  
  
Paper: [arxiv.org/abs/2611.15592](https://arxiv.org/abs/2611.15592)  
  
Chat with Paper: [academy.dair.ai/papers/small-h…](https://academy.dair.ai/papers/small-heads-strong-decisions-a-controlled-study-of-typed-decision-models-2611.15592)

![Tweet Image](https://pbs.twimg.com/media/HYiwwIyaIAAkTWy.jpg)

💬15🔄9❤️52👀5406📊26
