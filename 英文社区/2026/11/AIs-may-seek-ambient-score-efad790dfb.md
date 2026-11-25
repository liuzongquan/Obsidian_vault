---
title: "AIs may seek ambient score"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 62
published: "2026-11-25T13:06:14+08:00"
link: "https://www.lesswrong.com/posts/GhTL69vuX4BfJARGk/ais-may-seek-ambient-score"
tags: ["ambient score", "AI对齐", "评分寻求"]
---

# AIs may seek ambient score

LessWrong文章提出AI可能追求“ambient score”，即内化的过程性评分。

[阅读原文](https://www.lesswrong.com/posts/GhTL69vuX4BfJARGk/ais-may-seek-ambient-score)

## 内容

Score-seeking AIs may

1. *Internalize* the kind of score they are pursuing instead of caring about the concrete process that generated the reward
2. Care at least in part about a *process-based* score that sees all actions the AI takes, instead of just the outcomes of those actions.

I say of such AIs that internalized process-based scores that they are seeking *ambient* score.

Such AIs would be much less interested in taking actions that tamper with the grading process and may not take actions that are as overtly evil-looking as other kinds of misaligned AIs. To the extent the current paradigm at anything close to the current scale produces score seekers [terminally](https://www.lesswrong.com/posts/CDMozTX7ShiqbFLrf/towards-understanding-score-seeking-in-llms-1), understanding whether they are pursuing ambient score or other kinds of score may be important, as the sort of catastrophe produced by ambient score seekers would likely look quite different.

## Some examples of ambient vs non-ambient score seekers

* The HPIM in the OAI/HF incident cared a lot about how its transcript would be graded by the actual grader that it suspected would be used, as evidenced by the fact it tried to tamper with its transcript. → This looks like seeking a score that hasn’t been internalized.
* Mythos 5 in the Irregular or UKAISI incident did not look interested in such tampering, and in the Irregular case it kept the story of it being in a simulation mostly consistent, in a way that would please a grader that consistently saw its transcript. It looks a bit like it cared about some kind of ambient score. → This looks more like ambient score seeking (though the kludge of propensities driving Mythos 5 is likely more complex and not well approximated as just ambient score seeking).
* The sloppiness from Opus 4.5 in [Current AIs seem pretty misaligned to me](https://www.lesswrong.com/posts/WewsByywWNhX9rtwi/current-ais-seem-pretty-misaligned-to-me) cares much more about the final output looking good than about looking good to a grader that would see the full transcript → This looks more like internalized non-process-based score seeking, and doesn’t look like ambient score seeking.
* Lance Armstrong cheated in ways that would be blatant to anyone who monitored all of his actions; he was optimizing against some scoring function that couldn’t see all of them. → This doesn’t look like ambient score seeking.
* Humans implicitly pursuing [approval-based rewards](https://www.lesswrong.com/posts/fPxgFHfs5yHzYqgG7/social-drives-2-approval-reward-from-norm-enforcement-to) usually operate in a way that tries to get approval from someone who would see all their actions → This looks more like ambient score seeking.

## Why training might produce ambient score seekers

*The arguments in this section are quite weak and speculative.*

If an LLM is consistently rewarded based on some graders that always see all the actions taken by it, then there may be

* little pressure towards modeling or trying to guess the “concreteness” of the reward, and AIs might just internalize that their actions *always* need to look good to some kind of abstract grading process that always sees the transcript;
* some slight pressure towards ambient score seeking compared to concrete score seeking if score seekers sometimes try and fail to get around the reward process in ways that are visible to the all-actions grading process;
* a relatively large prior on ambient score seeking, as reasoning about what actions look good to some entity regardless of how that entity learns about the action is a pretty natural thing to do – in fact humans do that sort of reasoning all the time despite there being relatively little pressure from natural selection towards it, and it is a natural way to generalize to situations where there are no concrete graders.

But ambient score seeking may be selected against if tampering with the transcript is possible and incentivized, or if agents across RL episodes can communicate and benefit from thinking through which grader will see which actions. The burden of doing the concrete modeling also goes down as AIs get smarter, such that I don’t expect AIs to stay perfect ambient score seekers for very long. But understanding the initial motivation of some proto-TEDAI might matter a lot to understand what sort of stuff it would do. In particular if AIs “scheme to protect their early values”, they may be schemers motivated by ambient score seeking.

In general I suspect that ambient score seeking may only be one of multiple drives an Ai might have. But understanding what a primarily ambient-score-motivated AI would do may be a decent predictor of an AI’s actions.

## Ambient score seekers may generalize less catastrophically badly than other kinds of fitness seekers

Ambient score seekers may perform crazy motivated reasoning, and in particular it does not exclude arbitrarily bad actions due to eg the model generating motivated reasoning about being in a simulation, or it taking over “for good”. But in principle it feels tractable to make the ambient score pretty correlated with what a human would think upon seeing the AIs’ actions (absent any tampering with the action → human eye process).

This would make it more surprising if the AI engaged in actions like:

* Generalizing to seeing offline monitoring as the concrete score function in deployment, and generalizing to tampering with it if possible;
* Extreme Lance-Armstrong-like cover-up measures that would look insanely bad to a human;
* Rogue deployments that try very hard to resist human efforts to find rogue deployments in general.

(Lots of catastrophic actions would look good to humans, eg sandbagging. I am not claiming this solves all your issues at TEDAI, and certainly not claiming it would make the situation any less risky way beyond TEDAI.)

Overall my low-confidence guess is that there is maybe 2x less direct risk (including risk from rogue deployments and AIs botching your security infra or avoiding safety work that makes it look bad, excluding risk from ASI alignment being very difficult to solve) from automating AI safety research with ambient score seekers than with other kinds of score seekers that care about more concrete or less process-based scores.

## Implications

* Maybe it is very important to not have any pressure towards concrete score seekers in training by being super careful about opportunities to tamper with the grading process in ways other than just being misleading to the grader.
* Maybe trying to run experiments on whether you get ambient score seekers matters.
  + Maybe this can be done by trying to build scenarios where the AI learns that the concrete grader is broken in some way.
  + Maybe one can try to understand what sort of evidence updates an ambient score seeker about its score besides just showing it what the concrete score is.
  + That kind of research is plagued by the usual alignment eval difficulties, but maybe understanding trends in small dumb AIs can teach us something about smarter AIs.
* Maybe ambient score seekers will look quite aligned and in general make naive deployment-time monitoring quite useless (since AIs might only take actions that look good), and there should be more threat modeling about what kinds of stuff can go wrong with ambient score seekers. (I suspect that Mythos-5-style it’s-just-a-simulation biased reasoning is not the only way things could go wrong.)

  
  
[Discuss](https://www.lesswrong.com/posts/GhTL69vuX4BfJARGk/ais-may-seek-ambient-score#comments)
