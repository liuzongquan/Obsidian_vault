---
title: "Looping increases no-CoT time horizons (and CoT horizons even more)"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-12-03T09:26:49+08:00"
link: "https://www.lesswrong.com/posts/aBjTPLiXGSZnvk4oQ/looping-increases-no-cot-time-horizons-and-cot-horizons-even"
tags: ["循环 Transformer", "时间视野", "CoT"]
---

# Looping increases no-CoT time horizons (and CoT horizons even more)

实测四个开源循环 Transformer，分析循环深度对无 CoT 与有 CoT 时间视野的影响。

[阅读原文](https://www.lesswrong.com/posts/aBjTPLiXGSZnvk4oQ/looping-increases-no-cot-time-horizons-and-cot-horizons-even)

## 内容

## **Motivation**

Looped transformers are becoming increasingly relevant, with the recent release from [Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini/) and [the upcoming release of GLM-5.4](https://z.ai/blog/glm-5.4).

Looping allows models to do more reasoning internally without generating additional tokens, potentially making their reasoning harder to monitor through CoT.

I investigate two questions:

* How do no-CoT time horizons scale with recurrent depth across architectures?
* How does this differ when models are allowed to use CoT?

## **Experimental setup**

I use [Think Fast](https://arxiv.org/abs/2606.07157) to estimate 50% task-completion time horizons: the human completion time at which a model's fitted probability of success is 50% after chance correction.

I evaluate four open-weight looped model families:

* [Nvidia’s Dory 4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16)
* [Ouro 2.6B](https://ouro-llm.github.io/)
* [SenseNova-Loop 9B](https://huggingface.co/sensenova/SenseNova-Loop-9B)
* [Thinking Machines’ TML-d24-varloop-research](https://huggingface.co/thinkingmachines/TML-d24-varloop-research)

Evaluating each model on Think Fast with and without CoT, varying the number of recurrent passes. Due to compute constraints, I evaluate each model and pass count on 600 questions with CoT, compared to ~21,000 without CoT.

**Experimental details**

* Dory, Ouro and SenseNova are evaluated at 1–4 recurrent passes. TML is evaluated at up to 10.
* Evaluations use five-shot prompts, temperature 0.7 and one attempt per question per setting.
* With-CoT generations have a budget of 32,768 tokens, including reasoning and the final answer. Truncated generations receive zero credit.
* The 600 questions were sampled across 24 task families, covering a range of human completion times. An additional 200 examples were used to calibrate the sabotage detector and were not included in the time horizon estimates.
* Horizons are estimated by fitting a logistic curve against log human completion time, with chance-corrected scores and equal weighting across task families.
* Figures use question-only 95% bootstrap intervals using 10,000 draws. These intervals do not capture uncertainty in human completion time estimates or generalisation across task families.

## **No-CoT time horizons increase with diminishing returns**

Starting with no-CoT:

![image1_no_cot_time_horizons.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796252861/lexical_client_uploads/zpjvoqy1emnlqfzujuwa.png)

The results are broadly consistent with [Thinking Machines' findings](https://thinkingmachines.ai/news/inkling-2-mini/): ***increasing recurrent depth improves no-CoT time horizons, with eventual diminishing returns****.*

Interestingly, SenseNova's horizon peaks at two passes before deteriorating.

This is likely explained by differences in training. Dory and TML varied the number of passes during training, while Ouro was trained to make predictions after each pass. SenseNova, on the other hand, appears to have been trained for a fixed depth of two passes, so additional passes are likely just out of distribution.

![image2_training_schematic.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796252843/lexical_client_uploads/f2m5ws48m7n2lshczegz.png)

## **With-CoT time horizons seem to benefit more from recurrence**

What happens to these curves when we let the models use CoT? Plotting on a log graph, we get:

![image3_with_cot_time_horizons.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796252872/lexical_client_uploads/dliltj8in3jtzeqsfxon.png)

Enabling CoT substantially increases time horizons.

To get a better sense of whether looping benefits models more with or without CoT, we can plot the relative improvement in TH from additional passes, using one pass as the baseline.

![image4_relative_horizons.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796252886/lexical_client_uploads/urw3a9glyfvw3jgdti5a.png)

All four model families seem to benefit more (proportionally) from additional passes when CoT is enabled.

I'd be cautious about the *exact* shape of these curves though, given the smaller sample of questions for with-CoT.

**Matched-question comparison to address smaller question sample**

To check how sensitive our results are to the choice of questions, I recalculated the no-CoT horizons using the same 600 questions as the with-CoT evaluations.

![image5_relative_horizons_matched.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796252894/lexical_client_uploads/gkavj4ck7vs6sdwab16v.png)

The no-CoT curves look a bit different on the 600-question subset (Ouro no longer plateaus, for example), but we still see larger relative improvements with CoT across all four models at higher pass counts.

## **Relationship to previous findings**

These results might initially seem inconsistent with [Westover and Kuhn's finding](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P/looping-a-transformer-increases-no-cot-capabilities-more) that looping increases no-CoT reasoning more than general capabilities, but the experiments address different questions. 

Their work compares looping against other ways of improving model capabilities, whereas I compare the effects of looping with and without CoT on the same benchmark.

Consider this hypothetical example:

|  |  |  |
| --- | --- | --- |
| **Intervention** | **No-CoT TH improvement** | **CoT TH improvement** |
| Conventional model scaling | 2× | 20× |
| Increasing recurrent depth | 5× | 20× |

In both cases, with-CoT TH improves by 20×, but we get a much larger improvement in no-CoT TH from looping than from normal scaling. So both findings can be true!

Establishing how CoT and no-CoT time horizons scale across non-looped models would help contextualise these results (***a useful follow-up for anyone with some extra compute laying around!***)

## **Takeaways**

* No-CoT time horizons generally increase with recurrent depth, with diminishing returns.
* Increasing recurrent depth beyond the trained depth can degrade performance.
* Preliminary results suggest that with-CoT horizons can benefit proportionally more from recurrence.

Useful follow-ups would be:

* Establishing a non-looped model baseline
* Extending the with-CoT evaluations to more than 600 questions
* Extending these evaluations to GLM-5.4 once released

*Thanks to Francis Rhys Ward for suggesting these experiments.*

  
  
[Discuss](https://www.lesswrong.com/posts/aBjTPLiXGSZnvk4oQ/looping-increases-no-cot-time-horizons-and-cot-horizons-even#comments)
