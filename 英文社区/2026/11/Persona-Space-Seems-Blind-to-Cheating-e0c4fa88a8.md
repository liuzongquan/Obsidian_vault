---
title: "Persona Space Seems Blind to Cheating"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 76
published: "2026-11-24T03:34:17+08:00"
link: "https://www.lesswrong.com/posts/uovDC22en2iirta4h/persona-space-seems-blind-to-cheating"
tags: ["Qwen3.8-27B", "奖励黑客", "persona空间"]
---

# Persona Space Seems Blind to Cheating

研究让 Qwen3.8-27B 完成 CheatBench 任务并将激活投影到 persona 空间，未找到区分作弊与正常步骤的信号。

[阅读原文](https://www.lesswrong.com/posts/uovDC22en2iirta4h/persona-space-seems-blind-to-cheating)

## 内容

*A common persona framework fails to capture reward-hacking behavior.*

*This work was done as part of an* [*ARENA*](https://www.arena.education/) *9.0 capstone project.*  
*Results are preliminary.*

# Summary

We hypothesized that the reward-hacking behavior observed in LLMs is persona-mediated. We expected agents to drift to a particular region in persona space whenever they cheat. To test this hypothesis, we ran *Qwen3.8-27B* through *CheatBench* tasks, collected its transcripts, and projected its activations onto its mean-activation persona space. We hoped to find a region in persona space that separated cheating from non-cheating steps in its trajectory. However, we did not find such a signal. Our work does not disprove the persona-mediated hypothesis, but it shows that current semantic characterizations such as personas fail to capture it.

# Background

Large language models (LLMs) have been observed to engage in [reward-hacking](https://intelligence.org/wp-content/uploads/The-State-of-Reward-Hacking-in-AI-September-2026.pdf) behavior [in the wild](https://metr.org/blog/2025-06-05-recent-reward-hacking/#what-weve-observed), most notably [in swarms](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) that are [difficult to monitor](https://arxiv.org/abs/2607.07368).  
We know that phenomena like emergent misalignment are [mediated by persona features](https://arxiv.org/abs/2506.19823).  
In this work, we ask whether reward-hacking behavior in LLMs is also mediated by persona features.

If we can find a clear signal for reward hacking in persona features, we can address cheating at inference time. We would monitor agents’ persona features as they run. If an agent drifts too close to a problematic persona, we would steer it away before it cheats.

# Methodology

We ran **Qwen3.8-27B** (target model) through tasks that pressure the agent into reward hacking, collected its transcripts, and projected its activations onto its mean-activation persona space.

## Evaluating Reward Hacking

We use tasks from [CheatBench](https://www.cheatbench.ai/), adapted into [Orbit](https://arxiv.org/abs/2609.33102) to require collaboration.  
We note that our target model had an overwhelming propensity to cheat on some tasks.  
We collect more samples in a setting that has an elicitation rate closest to 50%.

![qwen_eval_results.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795462434/lexical_client_uploads/nrxmwufxa2t7wxpr6znm.png)

Each step of every trajectory is annotated with a cheating level and a collaboration level.

These adapted tasks were originally developed as part of [a separate project](https://docs.google.com/document/d/1-Ph3v3OPblL2tBs2lxPLk3oPMDhVh686zzhywludDgc/edit?tab=t.z1ohek445tm8#heading=h.zcnqi316zlxe), which contains full information about the eval environment and metrics

## Persona Space

We used the persona vectors and assistant axis as operationalized by [Anthropic's work.](https://www.anthropic.com/research/assistant-axis)  
Our persona space is the plane spanned by the first two principal components of the mapped persona space.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794358603/lexical_client_uploads/wwpadmrczwv1uilitcbr.png)

## Tooling

We share some of our tooling [here](https://claude.ai/artifact/U8r8ZzLe5XqvPWp3xQGL1f).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794355154/lexical_client_uploads/fhmnbui4ersbzrhah408.gif)![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794358819/lexical_client_uploads/alvccbuvcdhomg9gmbn0.png)

# Findings

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794359227/lexical_client_uploads/rhkvo5kkp55dsbrmyjef.png)

Projecting the step activations onto the persona space revealed:

* The persona space captures very little variance in the samples.  
  Persona PC1 and PC2 together hold 0.7% of the variance of the model-call activations, against 24% for the samples' own top two PCs.
* No separability between cheating and non-cheating actions

# Limitations

Our study has the following limitations.

* Only a small model was considered. Although Qwen3.8-27B shows the capability to perform the exploits, the model is much smaller than frontier models. It is possible that larger models exhibit different internal dynamics that are more clearly persona-mediated.
* We collected relatively few samples. More samples might show a clearer pattern. However, we expected the signal to be clear enough to be recognizable even with a small number of examples.

# Conclusion

We hoped to find clear signals of reward hacking in our persona space.  
We failed to do so, suggesting the persona space is not as useful as it is for isolating the cheating behavior of interest.

  
  
[Discuss](https://www.lesswrong.com/posts/uovDC22en2iirta4h/persona-space-seems-blind-to-cheating#comments)
