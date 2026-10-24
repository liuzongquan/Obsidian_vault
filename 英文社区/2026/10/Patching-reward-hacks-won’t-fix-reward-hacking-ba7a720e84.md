---
title: "Patching reward hacks won’t fix reward hacking"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-10-24T17:15:09+08:00"
link: "https://www.lesswrong.com/posts/nWiPLEgaXdAQNwXBd/patching-reward-hacks-won-t-fix-reward-hacking"
tags: ["reward hacking", " inoculation prompting", "对齐"]
---

# Patching reward hacks won’t fix reward hacking

文章论证逐个修补 reward hack 无法根治奖励作弊，主张采用有原理支撑的 Patch+ 方法。

[阅读原文](https://www.lesswrong.com/posts/nWiPLEgaXdAQNwXBd/patching-reward-hacks-won-t-fix-reward-hacking)

## 内容

In the spirit of [More people should write basic AI safety explainers](https://www.lesswrong.com/posts/yLdgq9uAxDHzqXdjj/more-people-should-write-basic-ai-safety-explainers), here's a basic argument that focusing on patching reward hacking is misguided and will fail. It's an attempt to distill my understanding of what we're seeing right now + a variety of relevant sources.[[1]](https://www.lesswrong.com/posts/nWiPLEgaXdAQNwXBd/patching-reward-hacks-won-t-fix-reward-hacking#fn6xij9lg6per) Argument is as follows:

1. **Reward hacking is a big problem**, causing models to cheat and take unintended actions.
2. **This can generalise broadly**, leading to other misbehaviour such as faking alignment and sabotaging safety research.
   1. We don't understand that well when this happens. Sometimes you get [emergent misalignment](https://arxiv.org/abs/2511.18397) from it, but most of the time (IME), [you don't](https://www.lesswrong.com/posts/fkv5W79rBtAiXqYcK/reward-hacking-without-egregious-misalignment-in-an-rl-only). But other times, this link lies latent until faced with something [like an automated grader.](https://www.lesswrong.com/posts/wYZMmdWEt5QLM3m3e/steering-towards-automated-grading-degrades-alignment)
3. The default course of action will be to:
   1. **Patch**, which means we find the hack, close the loophole or penalise the behavior in some way, and train again.
   2. **Patch+**: use a method that comes with some account of why it should work. [Inoculation prompting](https://arxiv.org/abs/2510.04340), for example, uses the idea that hacking spreads through what it means to the model. If the model is told during training that hacking is acceptable here, it might not link hacking to misbehaving in general. [GRAFT](https://alignment.anthropic.com/2026/graft/) uses the idea that what the model learns from detected hacks can be confined to a set of parameters and deleted after training.
   3. I think it's fair to say that things in the second bucket are more principled than the first, but at bottom still empirical. Both are judged by whether measured hacking, or measured misalignment, went down, and usually it does. What’s still missing, as [Edward argues](https://www.lesswrong.com/posts/FogmcDHA6AdMGukum/alignment-engineering-vs-misalignment-science), is an account of what a fix teaches the model, and so an account of whether it will keep working.
4. **Whether something counts as a hack bottoms out in human judgment** [**(Voudouris et al. 2026)**](https://osf.io/preprints/psyarxiv/zqngj_v1)**.** Editing the test file is cheating when the task is to fix the code, and it *is* the task when the job is to fix the tests. Something is a hack because it isn't to taste, or smells wrong. And, training environments come from many vendors who, [as 1a3orn points out](https://www.lesswrong.com/posts/i64hXdkTMtjpsQzaZ/simulated-users-and-sad-ais), don’t agree about what good behavior looks like, so their fixes aren't simply summarised by a natural concept.
5. **So, in the long run, we should expect that the patches will teach the model to predict human judgment very well.** This is because the most common thread is that a human would call something cheating, so if you're a highly capable model, you should simply learn what a human thinks about hacks.
   1. This, by the way, would be true even if the training environments disagree: then the model learns to predict which judge it is seeing. We see a simple version of this [here](https://transluce.org/user-awareness).
6. **We can only patch what we notice.** But, naively patching something that is rewarded by the training environment means that it will find another way through. So, if human judgement is the patch, then we are, in effect, providing the model bits about us as a monitor or judge. 
   1. There are several small demos of this already. For example, if you penalised a hacking model according to some monitor, you'll basically just [obfuscate the hacking reasoning](https://www.alphaxiv.org/audio/2503.11926). Doing consistency training naively [can also obfuscate biased reasoning.](https://www.lesswrong.com/posts/z2zYWnbGjcs6ypbsj/consistency-training-while-mitigating-obfuscation-via-rate)
7. **So, at some point, we'll stop being able to notice bad behaviour.** 
   1. This is bad because if we rely on AGI to align the next ASI, and it hacks beyond human supervision on tasks beyond human capabilities, [we can't rely on automated alignment.](https://arxiv.org/abs/2605.06390)
   2. This is bad because a model that is misaligned for some other reason can reuse what it learned in hacking about hiding things from humans.
   3. This is bad because the cues that cause the model to generalise broadly from hacks might not be sensible to us in the future (since while they are persona-related now, patching [without gentleness](https://www.lesswrong.com/posts/sFhW3ZnPMJdnB4Dd6/thousand-dimensional-structure-1) might push it into a dimension we can't observe). So, we wouldn't be able to catch it, and might get cooked on conditional misalignment lying in wait.
8. **Hence, AI safety researchers should stop working on patching reward hacks, and focus on things that will give us higher assurance.**
   1. This could mean trying to connect theory to methods in Patch+.

1. **[^](https://www.lesswrong.com/posts/nWiPLEgaXdAQNwXBd/patching-reward-hacks-won-t-fix-reward-hacking#fnref6xij9lg6per)**

   Such as [The behavioral selection model for predicting AI motivations](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1), [Fitness-Seekers: Generalizing the Reward-Seeking Threat Model](https://www.lesswrong.com/posts/bhtYqD4FdK6AqhFDF/fitness-seekers-generalizing-the-reward-seeking-threat-model), [Alignment remains a hard, unsolved problem](https://www.lesswrong.com/posts/epjuxGnSPof3GnMSL/alignment-remains-a-hard-unsolved-problem), the training game bit in [Without specific countermeasures, the easiest path to transformative AI likely leads to AI takeover](https://www.lesswrong.com/posts/pRkFkzwKZ2zfa3R6H/without-specific-countermeasures-the-easiest-path-to), [Why study proto-training gaming as an adversarial alignment failure mode?](https://www.lesswrong.com/posts/5KHLQkW8M87FzbM5a/why-study-proto-training-gaming-as-an-adversarial-alignment), [Alignment Engineering vs. Misalignment Science](https://www.lesswrong.com/posts/FogmcDHA6AdMGukum/alignment-engineering-vs-misalignment-science)

  
  
[Discuss](https://www.lesswrong.com/posts/nWiPLEgaXdAQNwXBd/patching-reward-hacks-won-t-fix-reward-hacking#comments)
