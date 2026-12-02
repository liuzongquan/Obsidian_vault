---
title: "A 60-day waiting period would delay ASI by only 126 days"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 76
published: "2026-12-02T23:52:53+08:00"
link: "https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days"
tags: ["ASI", "部署等待期", "起飞模型"]
---

# A 60-day waiting period would delay ASI by only 126 days

LessWrong用起飞模型测算：60天部署等待期只能把ASI推迟约126天。

[阅读原文](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days)

## 内容

Dario Amodei has [proposed](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) that AI companies should, after training a new frontier model, wait 60 to 90 days before deploying that model for internal AI R&D. Anthropic has committed to a shorter, 14-day version of this. He describes this as “a control rod that limits the speed of the AI automation loop and prevents it from accelerating out of control.” We find that, **in the AI Futures Project’s most recent takeoff model, a** **60-day wait delays superintelligence by about four months (126 days)**, and a 14-day wait by a month (37 days). [[1]](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#fnunvoiu51w2c) This is because research carries on with the best already-deployed model, which is only slightly behind.

## Introduction

In [We must pace the frontier](https://darioamodei.com/post/we-must-pace-the-frontier) Dario argues that if “pacing bought us even an extra year or two” before critical capabilities, “we could greatly reduce the risk that something goes seriously wrong”. In its current form, we think **Dario's pacing proposals would not buy an extra year or two**, regardless of whether that would be enough time to reduce risk.

In [We must pace the frontier, part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) he proposes a concrete mechanism: waiting 60 to 90 days before using a new frontier model for internal R&D. We model this using the AI Futures Project's latest takeoff model, and find that a 60-day wait delays superintelligence by about four months (126 days). [[2]](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#fn4vwikbovny9)

A waiting period is still worth having as a safety measure, but as a brake on RSI it can be ineffective if waiting periods are too short. To slow it meaningfully, the wait would need to grow substantially as capabilities increase. Dario’s essay leaves room for this: the proposal would let a qualified agency extend the wait. **However, it does not say when or by how much**. We think Anthropic should publish its intended schedule and its definition of internal R&D in advance.

We also model a more literal pause, in which *all* R&D stops for 60 days. A one-off halt delays ASI by only 3-6 weeks, but repeating the halt every time effective compute grows by 100-fold delays ASI by about 14 months, and halting after every model release delays ASI by about three years.[[3]](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#fnrx4e0n08a6f)

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/feb9a0775af4de64cda8f2c5d54c6aaef38205e2faa6d8a1ac6cd120647678e5/b3sno03lgntkuqgouc0v)

**Figure 1. The effect of waiting periods on the path to ASI.** Capability over time with no wait, a 14-day lag, and a 60-day lag, for one run of the AIFPM. The labels show the median changes.

Eli Lifland [reached similar estimates yesterday](https://blog.aifutures.org/p/reacting-to-darios-we-must-pace-the) (60-90 days: about 2 months to superhuman AI researcher and 3.5-5months to top-expert-dominating AI). In this post we go into some more detail.

*Thanks to Sid Baines, Andrew Draganov, Rieke Fruengel, Anthony Hughes, Angel Martinez, Daniel Tan, and Eli Lifland and Thomas Larsen from AIFP who gave us this model.*

## The Proposal

In [We must pace the frontier, part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), Dario Amodei proposes a waiting period:

> *Set at perhaps 60 to 90 days initially, with discretion for a qualified agency to increase it substantially – during which a frontier AI model with significantly greater capabilities cannot be used to enhance the capabilities of future frontier AI models.*

Anthropic has adopted a shorter version for itself:

> *For the first 14 days after training each model that advances the frontier of capabilities, we will not apply that model to research aimed at improving the capabilities of future AI models.*

This proposal involves a restriction on which model may be used for AI R&D, not whether research continues. During the waiting period, frontier labs would continue doing capabilities research with their previous model, so the newest model’s contribution to R&D arrives some number of days, , later.

## Implementing the waiting period into AIFM

We used AIFP’s latest (Q3.5) version of the AI Futures Model with author-adjusted forecasts. These are parameter distributions hand-matched to match [post-METR views](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/). Every result below uses the same 500 draws, with the model run out to 2100 and every wait starting on 1st December 2026.

**AIFM does not model discrete model releases.** Instead, capability rises smoothly, and AI R&D always uses the current capability level. We added in waiting periods in *two ways*:

1. **Lag.** AI R&D uses the capability level from  days earlier.
2. **Lag after each release.** A new model counts as “released” each time effective compute has grown by a fixed step since the last release. We set the step separately for each draw as the model’s own average growth in effective computer per Anthropic frontier release between May 2025 and 2026. The median step is about 0.4 OOMs. Releases come faster as takeoff speeds up (see Appendix).

We also model two further schedules:

* **Longer and growing waits.** We model a fixed 90-day wait, and two schedules that start at 60 days and grow. 1) The waiting period doubles at the superhuman AI researcher milestone, and 2) linear growth of 30 days per year.
* **Longer wait added later.** A 14-day lag from now (Anthropic’s policy), rising to 60 days once a draw reaches the superhuman AI researcher or top-expert-dominating AI.

## Results

**A 60-day wait delays ASI by 126 days.** Using the *lag* variant, we plot the median delay to each milestone from a 14- and 60-day lag. A 60–90 day waiting period delays superhuman AI researcher by 52-70 days and top-expert-dominating AI by 101-136 days. This roughly matches Eli’s [recent post](https://blog.aifutures.org/p/reacting-to-darios-we-must-pace-the) (2 months and 3.5-5 months).

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796225158/lexical_client_uploads/dzjashe7mfukozijlrny.png)

***Figure 2****. Median delay from a 14-day and 60-day lag, by milestone, with the two forecasters’ draws pooled. Error bars are 10th and 90th percentiles.*

**Modelling discrete releases makes essentially no difference.** Results barely change in this variant: ASI delays change by a few days at most.

**Adding a longer waiting period at particular milestones.** We model an initial 14-day waiting period, growing out to 60 days once the run reaches superhuman AI researcher or top-expert-dominating AI researcher.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796225177/lexical_client_uploads/h3pztwpcw6ceisc2lmvs.png)

**Figure 3.** Median delay when Anthropic's 14-day waiting period runs from now, or rises to 60 days once a draw reaches a particular milestone.

### Longer and growing waits.

We model various waiting schedules below:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796224788/lexical_client_uploads/zy1vqteutpkpcncyjwbv.png)

**Figure 4.** Median delay from fixed and growing waiting periods, by milestone.

## Conclusion

Waiting periods give frontier AI companies valuable time to test new models. Dario’s essay gives a qualified agency discretion to “increase it substantially”, but specifies no trigger, amount or timeline, and does not define "substantially greater capabilities” that would trigger a wait. He says that they “may increase the number of days over time” and “will publish updates as we adjust the waiting period”.

We think that Anthropic, and any frontier AI company adopting a similar approach, should publish:

* **The schedule, in advance.** The capability thresholds at which they plan to lengthen waiting periods, and by how much, accepting that the schedule may need to change.
* **How they will define ‘internal R&D’.** Deciding which tasks the new model can and cannot be used for internally relies on this definition.

## Appendix

### Median delays to ASI

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/ca7d27927ce99f8b34fa7ee65d84628e56f3a3fed30e46317d69f290d3834961/ewvuaqmm6l38qpx6r0g3)

**Figure A1.** Median delay from 14-, 60- and 90-day waiting periods.

### Halting all R&D

A different, more ambitious, policy would stop all capabilities R&D (humans or AIs) for a number of days after each model release. As expected, the effect is an OOM larger than the waiting period proposal.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796224894/lexical_client_uploads/vywr8jwkzxpje2emousg.png)

**Figure A2.** Median delay from 14- and 60-day waits modelled as continuous lag, lag after each release, a strict halt after each release, and a strict halt after every 2 OOMs of effective compute.

### Days between model releases

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/940aa8e7096388afcf9d59b8338d958798f3284bac42c9802323b554e349d2ce/z5wn6jfrspmsofiqqvxk)

**Figure A3.** Days between releases in the discrete-release version of the model.

1. **[^](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#fnrefunvoiu51w2c)**

   We use the latest version of the AI Futures Model (November 2025 Q3.5 update), with Eli Lifland’s and Daniel Kokotaljlo’s adjusted forecasts, and add our own implementation of the waiting period. Thanks to Eli Lifland for sharing the code and forecasts.
2. **[^](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#fnref4vwikbovny9)**

   This uses the AIFP's definition of ASI, based on effective compute thresholds. For any given waiting period, higher effective compute thresholds are subject to longer delays, and we're implicitly assuming that their threshold for ASI is "game over". If "game over" actually happens at a lower effective compute threshold, then waiting periods are less effective; conversely, if "game over" happens at a higher effective compute threshold, then waiting periods are more effective.
3. **[^](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#fnrefrx4e0n08a6f)**

   This delay naturally depends on how often a "release" occurs, which makes it vulnerable to gaming by AI companies doing "releases" at wider capabilities gaps. We model it assuming that AI companies do not game this rule, which is probably inaccurate in practice. For this reason, we also study research halts which trigger after hitting certain capabilities thresholds.

  
  
[Discuss](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days#comments)
