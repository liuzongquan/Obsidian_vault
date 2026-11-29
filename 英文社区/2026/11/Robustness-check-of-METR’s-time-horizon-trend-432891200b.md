---
title: "Robustness check of METR’s time horizon trend"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 80
published: "2026-11-29T16:46:08+08:00"
link: "https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend"
tags: ["METR", "时间跨度", "倍增时间"]
---

# Robustness check of METR’s time horizon trend

作者对METR模型时间跨度分析做不确定性传播复算：倍增时间稳健，但绝对时间跨度置信区间扩大14%，计入失败人类尝试后提升28-47%。

[阅读原文](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend)

## 内容

The doubling time is robust, though the exact time horizons are not

*[AI use: Practically all the code was written by AI. The text in the GitHub repo documentation was written by AI and edited by me. The analysis ideas were conceived jointly. The text of this blogpost was written entirely by me.]*

# TL;DR

I refined one aspect of METR’s analysis of [model time horizons](https://metr.org/time-horizons/). In the original analysis, the human completion time of each specific task is taken as the average time of successful human attempts. It is treated as a precisely known quantity. This disregards failed attempts, uncertainty in estimation from few attempts, and tasks where no human succeeded and so some heuristic time estimate was used. I propagated this uncertainty through to model time horizons and doubling times.

I found that doubling times are quite robust - they move less than 10% in every variation of the analysis. The model time horizons themselves, however, are less robust. Horizons’ confidence intervals widen by 14% when the uncertainty in the human times is included. A systematic error the size of the between-person spread moves horizons by a factor of 2.3 in either direction. Considering failed human attempts raises horizons 28–47%. One bias I cannot test (stronger baseliners on harder tasks) could change the doubling time; I ask METR for the data to test it.

[Repo with code and documentation of my analysis](https://github.com/ofir-reich/metr-time-horizon-reanalysis/tree/reanalysis/reanalysis).

# Introduction

METR’s chart of [model time horizon vs. release date](https://metr.org/time-horizons/) has been called “[the most important chart in the world](https://thezvi.substack.com/i/195763211/the-original-most-important-chart).” You’ve all seen it.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/Z5tdetbhe33dZGtk6/e8abcc67f2859917b615b3151a4386ea729c600151276fa6adefe4a57577e2e5/idjeula6wznx2mn0cjkz)

*Source: METR*

The trendline on this chart produces the time horizon doubling time. But behind each datapoint in this graph lies another graph, which estimates each model’s time horizon (the y-axis value in the graph above). An example of such a graph is:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/07d8b77673417e259b123b87da80722503a3d73f6893d283a211dfb47ff56881/g7ebdndobpzikoxkphcy)

*Source: METR*

They use a range of tasks, each with a different human completion time, and measure AI models’ success rate for each of these tasks, then fit a logistic curve to come up with the specific model’s 50% (or 80%) success time horizon. My analysis is about the values on the x-axis of this second graph - human completion time - where they come from, and how they are used.

# Sources of error

## Issue A: Discarding failed attempts

In order to estimate the completion time of a specific task, METR used human “baseliners” to attempt the task, and calculated the task completion time as the average time it took baseliners *who succeeded* in completing the task to perform it. These are called “runs”. Suppose for example some task had 4 human baseliners attempt it, i.e. it has 4 runs, whose results were:

|  |  |  |
| --- | --- | --- |
| Succeeded | after | 20 minutes |
| Succeeded | after | 5 minutes |
| Failed (gave up) | after trying for | 30 minutes |
| Failed (gave up) | after trying for | 25 minutes |

The original analysis discards the failures, takes only the two successes and estimates the task completion time as

geometric\_mean(5 minutes, 20 minutes) = 10 minutes.

If the two failed runs were never attempted, the estimate and subsequent analysis would stay exactly the same. But in this case it seems the failed baseliners would have taken at least 30 and 25 minutes respectively to complete the task, so it sounds like we’re underestimating the task completion time. Put another way, if the task was slightly *easier*, so that the two failed baseliners would have succeeded, instead of failed to complete the task, in their final minute of trying, we would have had two more points incorporated in the geometric mean and making the completion time *longer*, contrary to what we want.

This is acknowledged in METR’s note, [Clarifying limitations of time horizons](https://metr.org/notes/2026-01-22-time-horizon-limitations/):

> We didn’t incorporate failed baselines into time estimates because baseliners often failed for non-relevant reasons. If we used survival analysis to interpret an X-hour failed baseline as information that the task takes >X hours, we would increase measured task lengths.

I tried to fix this bias in my analysis - see [Stage 3: Considering Failed Attempts](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#Stage_3__Considering_Failed_Attempts).

## Issue B: Neglecting uncertainty in the estimated completion time

Forgetting about the failures for a minute, the 10 minute estimate still came from averaging a small number of datapoints, and so carries uncertainty. (Many tasks end up having a very wide distribution of completion times by different baseliners.) But the analysis then forgets this “10 minutes” number came from an estimate, which has some uncertainty, and treats it as a constant (even when bootstrapping for confidence intervals). This is also acknowledged in METR’s note [Impact of modeling assumptions on time horizon results](https://metr.org/notes/2026-03-20-impact-of-modelling-assumptions-on-time-horizon-results/#noisy-task-length-estimates) where they also implement a correction. I build on that analysis, and refine it slightly - see [Stage 2: Measurement Error](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#Stage_2__Measurement_Error).

## Issue C: Non-representative population

Each task has a distribution of completion times across baseliners. Now, treating the average baseliner in this sample as representative of “how long this task takes a human being” assumes they somehow represent human beings. We could easily imagine a world where METR obtained baseliners who were weaker or stronger (quicker or slower) than the typical human being we would like to compare to. So using their completion times as absolute numbers (“2 minutes”, “1 hour”) risks an external validity problem. This isn’t really a bias so much as a potential source of error in interpretation of the results. But I try to check robustness with respect to this factor. See the [systematic bias](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#A_systematic_bias_in_completion_times__coherent_____shift_) section in Stage 2.

## Issue D: Cohort Selection Bias

Related to this, a real source of bias is if there is a correlation between the ability (quickness) of the baseliner and the tasks this baseliner attempts to solve. It stands to reason that more able baseliners attempt more complicated tasks, seeking a challenge. If they had tried easier tasks, they might have completed them more quickly than the baseliners who did in fact attempt those tasks. Therefore, our estimate for completion time might be skewed such that harder (longer) tasks are underestimated while easier (shorter) tasks are overestimated. Correcting this would steepen the slope and shorten the doubling time. With the available data, I can neither test this hypothesis nor estimate the effect size, so I submit a request for more granular data at the end of this post.

I now proceed to describe my analysis, in stages. Stage 1 recovers the individual human completion times the rest of the analysis needs. Stage 2 deals with B (noise in the estimates) and, through a systematic-shift scenario, with C (unrepresentative baseliners). Stage 3 deals with A (failed attempts). Stage 4 is about D, which I can't test without more data.

# Stage 1: Imputing Floored Completion Times

(This stage recovers the sub-minute individual completion times that the rest of the analysis uses. You can skip it if you’re only interested in the corrections to the published results.)

METR publicly shared their analysis code, which includes the geometric mean for every task, human\_minutes. They also included the dataset of all human baseliner attempts for all tasks, with their time and result (success or failure). I need these individual times for my analysis. However, in their data, taking the geometric mean of the successful attempt completion times does not exactly match the exported human\_minutes, used in their analysis.[[1]](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#fn9wy6z4nru5b)

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/Z5tdetbhe33dZGtk6/a119ce172a1867ae1c7b754d1117cfa397f1af947ff9cdf1171d9069e68a4f15/gkxgh4mg2qfzvtlwwhkd)

For SWAA tasks there is no issue - they coincide perfectly.

For RE-Bench they don’t either, but human\_minutes there follows some other, unpublished convention (sessions were capped at 8 hours), so I leave it as is.

For HCAST, I discovered that this is because their individual completion times were floored to whole minutes. The evidence is that:

1. The completion times are always an integer number of minutes, indicating some rounding scheme. But human\_minutes is a non-integer float.
2. For tasks with only one successful baseliner, completion\_time = floor(human\_minutes). Sometimes this even makes completion\_time equal 0.
3. More generally, human\_minutes always lie between the geometric mean of the exported completion times, and the geometric mean of (the exported completion times + 1 minute). So the best explanation is flooring.

I can’t reconstruct the original values of completion times exactly, but I need some consistent set of values to perform the rest of the analysis. In order to work with a set of values which are consistent with the exported mean and without the downward bias, I impute for each task a constant δ (from 0 to 1 minute) that makes the geometric mean of individual successful attempts equal the exported human\_minutes:

\text{human\_minutes}\_{task} = \text{geometric\_mean}(\{\text{completion\_time}\_{task,i}+\delta\_{task}\})

For code and more details, see the [repo](https://github.com/ofir-reich/metr-time-horizon-reanalysis/tree/reanalysis/reanalysis/stage-1-export-archaeology). I also made these imputed values available in the repo, for anybody else interested.

In subsequent parts of the analysis we forget this imputation step ever happened and treat these imputed individual completion times as if they were the true ones.

# Stage 2: Measurement Error

In this stage, we consider the uncertainty coming from the fact that the task completion times were estimated from data, often just the average of a small number of successful baseliner attempts.

## Estimating per-task uncertainty in human completion time

This is a slight refinement of the strategy used in METR’s [Impact of modeling assumptions on time horizon results](https://metr.org/notes/2026-03-20-impact-of-modelling-assumptions-on-time-horizon-results/#noisy-task-length-estimates). They estimate a single universal value for the variance of log completion time and use SIMEX to gauge its effect. They model the noise as multiplicative lognormally distributed independent noise (with one global variance parameter). I refine it by having a Bayesian Hierarchical model for this per-task variance, which has two effects:

1. Tasks with many successful baseliner attempts can have a variance that is more closely determined from their data, and tasks with few successful attempts get the prior value.
2. I allowed different distributions of noise variance for HCAST and SWAA.

I fit the model and these are the results. For HCAST, because there are so few successful attempts for each task, the data cannot distinguish task-to-task differences in σ from sampling noise of 2-4 runs. The result was a prior with infinite strength, so that all HCAST tasks get σ=0.89, slightly higher than METR’s σ=0.78. For a sense of scale, σ=0.89 in log-space means a factor of 2.4x.

For SWAA, the prior has much lower strength and individual tasks have different variances, typically shrunken from the raw estimate STD(ln(completion\_times)) which doesn’t consider the prior. The typical σ is 0.30 - lower than in HCAST (and than METR’s global σ).

For “estimate” tasks I use METR’s assumed σ=1.05. RE-Bench borrows HCAST’s prior.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/Z5tdetbhe33dZGtk6/d933bcbe90d9e3a4509f9d268c8c24b8d91c9f832b6bb12ad2ffa50cbaa56a33/af1f6yej7xfhsqvzihci)

*Each dot is one task, sized by its number of successful baseline attempts. The x-axis is the standard deviation of log completion times measured directly from those runs; the y-axis is the estimate after considering the prior. A dot on the diagonal (dotted line) would be unchanged; the dashed lines are each source's prior. SWAA tasks are pulled part-way toward their prior, more so with fewer runs. Every HCAST and RE-Bench task has y=0.89 because of the infinite-strength prior.*

To recap, the output of this is a multiplicative uncertainty which is LogNormal with task-specific variance parameter . We can now use this uncertainty to see how it affects model time horizons and doubling time.

## Propagating the uncertainty to the time horizon analysis

I follow METR’s method of bootstrapping to find confidence intervals for model time horizons and doubling time. METR’s bootstrapping follows this rough scheme:

1. Bootstrap, i.e. draw random samples of, which tasks are included in the estimation, and which attempts of each model are included.
2. Refit each model’s logistic curve with those values to produce a time horizon for each model.
3. Use those model time horizons (and release dates) to estimate time horizon doubling time.

### Independent errors

I changed the bootstrapping slightly so that now it incorporates the uncertainty in task human completion times. I added to step 1 drawing a random independent error from the noise distribution for each task and applying it (multiplicatively) to the human\_minutes value of that task. Then steps 2 and 3 are the same - using that new value of human\_minutes to estimate the time horizon of each model, and from those estimating the doubling time. I look at what happened to both results.

Per-model 50%-horizon 95% confidence intervals widen by a median of about 14 percent.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/Z5tdetbhe33dZGtk6/4b4cca85b134e95588b65401c3375d52e5625618502f88e543d032bdf6fc8d70/hemztru2oaya0hzhoav0)

The doubling time, however, barely moves: its 95% confidence interval grows by only about two days, from 53 to 55 days wide.

This is because independent errors average out across 170 tasks. What does *not* average out is a systematic error shared by all tasks at once - the next section.

### A systematic bias in completion times (coherent ±𝜎 shift)

In this section, I follow the same bootstrapping scheme above, but instead of drawing an independent error for each task, we assume the deviations are all in the same direction, and are due not to statistical noise but to a systematic error, for example baseliners not representing the intended reference population, as described in [Issue C](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#Issue_C__Non_representative_population) above. To check how strong this effect is, we create one “draw” where all task completion times are shifted by +1 , and one where all completion times are shifted by -1 (these are still multiplicative shifts). Note that this is a shift by the standard deviation, , and *not* by the standard *error*, . It is about bias, not about noise. Also note that  is some order of magnitude estimate for potential bias in baseliner representativeness: we use the spread between baseliners to estimate their average’s potential deviation from the reference population - this is not a provable bound or anything, just a reasonable yardstick for the order of magnitude of that deviation.

For each of these two draws, we run the full estimation again. The results are as follows:

|  |  |  |
| --- | --- | --- |
| scenario | 50%-horizon (geo-mean over SOTA-at-release[[2]](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#fnqi3tiirg99h) agents) | doubling time |
| all tasks shifted down 1 | 7.2 min | 217 days |
| published | 16.4 min | 201 days |
| all tasks shifted up 1 | 37.6 min | 187 days |

The absolute horizon swings by a factor of about 2.3 in each direction — it is very sensitive to a systematic error in the baselines. The doubling time moves by under 10% even under the full ±1 shift, because shifting every task by a similar factor slides the horizon-versus-date line up or down without much changing its slope. The small movement that does occur comes from the shift not being perfectly uniform: long HCAST and RE-Bench tasks shift more than short SWAA tasks.

I also repeated METR’s SIMEX analysis with my per-task  instead of METR’s global 𝜎, and the results were broadly unchanged, so I don’t get into them here. The interested reader can find them in the repo [here](https://github.com/ofir-reich/metr-time-horizon-reanalysis/tree/reanalysis/reanalysis/stage-2-measurement-error#simex-with-per-task-%CF%83).

# Stage 3: Considering Failed Attempts

As mentioned in [Issue A](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#Issue_A__Discarding_failed_attempts) above, failed attempts were ignored in METR’s analysis. I’ll repeat the quote above:

> We didn’t incorporate failed baselines into time estimates because baseliners often failed for non-relevant reasons. If we used survival analysis to interpret an X-hour failed baseline as information that the task takes >X hours, we would increase measured task lengths.

If this means that some baseliners marked “gave up” after a while, never really trying to complete the task, while all baseliners which tried to complete the task eventually did, then discarding those attempts is justified. I cannot adjudicate this cleanly from the data, but this assumption sounds a bit extreme (for example, below we see that longer tasks had higher failure rates). I try to make the opposite assumption, which is that all failures were for relevant reasons: a baseliner failing after X minutes means they tried for X minutes and did not succeed, so that their true completion time would have been larger than X minutes. This means METR’s estimate, which uses only successful attempts, is biased downwards. I make even stronger assumptions for parts of this analysis, summarized in this table:

|  |  |  |
| --- | --- | --- |
| **Tier** | **Method** | **Assumption** |
| 1 | Hard bounds - the geometric mean of all attempt times (failures at give-up time) bounds the true one from below | Failed attempts would eventually have succeeded |
| 2 | Kaplan–Meier — nonparametric survival of completion time | Non-informative censoring |
| 3 | Censored-lognormal MLE, σ from [Stage 2](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#Stage_2__Measurement_Error)'s σ analysis | Completion time is lognormal, σ known |

## How many failed attempts are there?

28.5% of the 793 baseliner attempts ended in failure. Failure was more common on the longer, harder tasks (see chart below). These were not quick give-ups: the median failed attempt lasted almost two and a half hours.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/c13ad1dc1c1703ee829c767c67944845cfffa4e1e84a1006ed71ff8297aec923/jfltmlt8h6tvcmqnhtpq)

## Tier 1 - hard lower bounds

This tier requires the most minimalistic assumption - that a failed attempt which took X minutes would have taken *at least* X minutes to complete successfully. With only this assumption, we can get a lower bound for the true completion time of each task that had any failed attempt. We can take the time of all attempts of a task - successes and failures - and perform the geometric mean over those. This gives a lower bound for the geometric mean of true completion times, and so a lower bound for human\_minutes. In the 16 tasks where all attempts failed, the source of the published human\_minutes is a researcher’s estimate (since there were no successful attempts to average over). We can compare our lower bound to the published human\_minutes.

For 7 of the 16 all-failure tasks, the published human\_minutes sits *below* this lower bound, which shouldn’t happen. This is by a median factor of 2.9. (For example: the task blackbox/apron is published at 10 minutes, yet eight baseliners all failed it, one after 368 minutes.) Even on tasks that had some successes, counting each failure at its give-up time puts the bound above the published value for 35 of the 56 tasks, by a median factor of 1.25×. The chart below shows every task with a failed attempt (tasks with no failures would sit on the diagonal, so are omitted); diamonds are the 16 tasks where every attempt failed.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/Z5tdetbhe33dZGtk6/43b92a53d515347225d0f1a3e48cd28339a22a7ef4fb0306db6c10636c5f5c8c/ht8junrazocxbtsvtuth)

Note that this really is a lower bound and not an estimate - some baseliner could start a task, see that it’s very difficult and would take them very long, and abandon it quickly, yielding a failed attempt with a time that is much shorter than the true completion time.

## Tier 2 - Kaplan–Meier

Here we need a stronger assumption - that censoring is non-informative. That is, that a baseliner giving up after some time is not indicative of how much time they have left to complete the task. But since giving up probably means the remaining time is larger than the distribution suggested by other, successful, baseliners, this estimate is probably lower than the actual value.

The Kaplan-Meier median comes out about 1.5× the naive geometric mean of the successes.

## Tier 3 - censored-lognormal MLE

Here we make an even stronger assumption - that the distribution of completion times for each task is Log-Normally distributed with the per-task σ estimated in Stage 2. The failed attempts then become censored datapoints, meaning they only tell us that this attempt took *at least* this long and the remaining duration is according to the distribution for that task. We can then fit μ for each task using MLE. For tasks with no failed attempts, this returns the original human\_minutes. All-failure tasks have no MLE, so get their Tier 1 bounds. Here are the results for the 59 tasks with at least one success and one failure.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/Z5tdetbhe33dZGtk6/4485fe766a7a0675fd6eedd4ec2cba64bcf4e21690b4b85722823ccc5032e003/tcyjiualjlz7b9ouy6wx)

The correction factor - the ratio of MLE estimate divided by the naive geometric mean - has a median of 1.47× across the 59 correctable tasks.

## Propagating the correction to the time horizon analysis

Across different variations of these corrections, time horizons rise by 28% to 47%, while the doubling time is again relatively robust, and shortens by only 4-5%.

# Stage 4: Cohort Selection - Request For More Data

This is a stage of the analysis that I cannot perform, because I don’t have the full de-anonymized data. As explained in [Issue D](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#Issue_D__Cohort_Selection_Bias) above, it’s possible that the longer (and harder) tasks were attempted by more capable (hence, quicker) baseliners, and so the estimated completion time over-estimates for shorter tasks and under-estimates for longer tasks. This could tilt, not just shift, the x-axis, which could change the slope and actually affect the estimate of doubling times.

To test this hypothesis and perform some correction, I would need **pseudonymous baseliner ids** attached to the public baseliner attempts dataset. This doesn’t seem like a serious privacy concern, so I’d be happy to receive it under whatever conditions work for METR. Barring that, running some version of a test of this hypothesis to quantify it (idea [here](https://github.com/ofir-reich/metr-time-horizon-reanalysis/blob/reanalysis/reanalysis/stage-4-cohort-selection/README.md)), would help get a sense for how large the effect is.

Looking back at the analysis, I think this might actually be the most important part, since it’s the only one that might seriously affect doubling time, and not just the absolute horizons.

# Conclusion

Here’s a summary of the different analysis variations and their effect on time horizons and doubling time.

|  |  |  |
| --- | --- | --- |
| **What changes** | **50% time horizons** | **Doubling time** **(published: 201 days)** |
| Independent noise in human times | intervals ~14% wider (median) | interval ~2 days wider; center unchanged |
| Systematic error of one between-person spread (±1σ) | ×2.3 / ÷2.3 | −7% / +8% |
| Counting failed human attempts | +28% to +47% | −4% to −5% |
| Stronger baseliners on harder tasks | untested | untested: the one factor that could have an effect |

1. **[^](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#fnref9wy6z4nru5b)**

   All results are on Time Horizon v1.0, the paper’s 170-task suite. Everything reruns on v1.1 (see repo), with the same qualitative conclusions. The screenshots in the intro are for v1.1, but are for illustration anyway.
2. **[^](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#fnrefqi3tiirg99h)**

   SOTA-at-release agents: the 17 models that were state of the art at release - the data for METR's trend line fit.

  
  
[Discuss](https://www.lesswrong.com/posts/Z5tdetbhe33dZGtk6/robustness-check-of-metr-s-time-horizon-trend#comments)
