---
title: "I do think any good benchmark should be customizable by the user to weigh towards what they care abo..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 76
published: "2026-11-18T13:46:11+08:00"
link: "https://x.com/jerryjliu0/status/2122929339742502983"
tags: ["ParseBench-2", "基准定制", "指标优化"]
---

# I do think any good benchmark should be customizable by the user to weigh towards what they care abo...

Jerry Liu介绍ParseBench-2将指标设计作为目标优化问题，让用户按场景严重程度定制基准权重。

[阅读原文](https://x.com/jerryjliu0/status/2122929339742502983)

## 内容

I do think any good benchmark should be customizable by the user to weigh towards what they care about the most.  
  
This is typically hard to do for benchmarks measured with deterministic metrics. That's why in ParseBench-2, we treated metric design as a goal-oriented optimization problem!   
  
1. Let the user specify a severity policy for different scenarios  
2. Optimize metrics to fit that objective.   
  
More details in the paper: [arxiv.org/abs/2611.17400](https://arxiv.org/abs/2611.17400)

![Tweet Image](https://pbs.twimg.com/media/HXYoypHaUAEIHLX.jpg)

![Pierre-Loic Doulcet](https://pbs.twimg.com/profile_images/2115260994083803136/QBtKQ1nm_normal.jpg)

Pierre-Loic Doulcet@hexapode

I agree with [@jerryjliu0](https://x.com/jerryjliu0)'s sentiment.  
  
[Rant on]  
  
Some of the reactions to ParseBench 2 from competitors have been pretty disappointing.  
  
We've seen personal attacks, bad-faith interpretations of the benchmark, and criticisms that suggest some people haven't actually taken the time to understand what we built.  
  
One example that stood out:  
  
"Look, there's underlined text in a table cell, and if our parser misses the underline, the benchmark penalizes us. This is scandalous!"  
  
Well... yes? If the dataset evaluates underline preservation, missing underlines gets penalized. That's kind of the point.  
  
Another interesting one: calling for an end to benchmarks, only to release two new closed benchmarks a few days later, while promoting a proprietary "LLM-as-a-judge" evaluation that conveniently ranks your own parser first.  
  
(Surprise: vendor preferences can be embedded in evaluation prompts too!)  
  
There have been dozens of takes like these, often from people who clearly haven't looked into how ParseBench 2 actually works. At times, it's felt more like a coordinated effort to discredit the benchmark than a genuine technical discussion.  
  
[/Rant off]  
  
Here's the thing: every vendor will continue publishing benchmarks. That's how this industry works.  
  
And every benchmark, including ours, will have flaws and biases. We naturally measure the things we care about.  
  
That's fine. It's worth discussing. It doesn't justify personal attacks.  
  
I'll continue taking valid feedback seriously and improving and expanding ParseBench. I genuinely want us to get closer to a fairer, more useful benchmark.  
  
Because ultimately, I care about the quality of what we ship, not winning a marketing argument.  
  
And with ParseBench 2, we actually built some pretty cool things that I think deserve more attention:  
  
1. User-defined evaluation policies  
  
To our knowledge, ParseBench 2 is the first parsing benchmark that lets users define their own penalty policies, instead of blindly accepting the benchmark creator's preferences (including ours).  
  
Try it: [parsebench.ai/lab/index.html](https://www.parsebench.ai/lab/index.html)  
  
We're working on making this easier to use, customize, and export.  
  
2. Metrics designed to reflect what actually matters  
  
We spent a lot of effort making sure different models get a fair evaluation, without unnecessarily penalizing formatting differences or model-specific quirks.  
  
We also developed a technique to better align scoring metrics with the user's chosen evaluation policy.  
  
This means we can distinguish between errors based on their actual severity, rather than relying purely on traditional edit-distance metrics that may treat very different mistakes similarly.  
  
You can explore the metrics, different severity policies, and our analysis of dozens of other benchmarks here:  
  
[parsebench.ai/compare/index.…](https://www.parsebench.ai/compare/index.html)  
  
I'm genuinely impressed by the technical work coming out of some of our competitors. Some teams are doing incredible things, and I have a lot of respect for that.  
  
I'd love to see more technical discussions, more reproducible evaluations, and less high-school-level drama.  
  
Anyway, back to building.

[🔗 View Quoted Tweet](https://x.com/hexapode/status/2122927213657895161)

💬5🔄0❤️8👀838📊5
