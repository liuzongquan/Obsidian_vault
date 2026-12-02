---
title: "Synthetic vs Empirical Evaluations: Unaffordable vs Useless"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-12-02T18:22:21+08:00"
link: "https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless"
tags: ["AI评估", "合成数据", "实证数据"]
---

# Synthetic vs Empirical Evaluations: Unaffordable vs Useless

文章区分AI评估中的合成数据与实证数据，指出实证评估难以覆盖高风险场景、合成评估成本过高。

[阅读原文](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless)

## 内容

(Where by “useless”, we obviously don’t mean they are *completely* useless. And by “unaffordable”, we mean “it can be prohibitively difficult to do well”. For details, see the text.)

**TL;DR:** We can distinguish between synthetic and empirical data used in the creation of AI evaluations. Empirical data comes directly from real situations sufficiently similar to those where an AI might be deployed. Synthetic data, on the other hand, is constructed without such direct contact with representative deployment situations. The distinction poses a spectrum, rather than a binary dichotomy, and has bearing on the information value of AI evaluations: empirical evaluations generally can't provide strong evidence of how an AI would behave in many high-stakes situations (like those that are unprecedented), whereas synthetic evaluations that would properly mimic those situations are not affordable in practice.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/84e01c3ce30346f455a92def07ce4d06f52e5d30c70c09489ffcf07a101c944b/njalwbf6lmlnfh6yqgpo)

The goal of this post is to introduce the above-mentioned distinction between synthetic and empirical data. This helps us understand why it is difficult to construct testing environments that are realistic enough to predict how highly capable AI systems will behave when deployed.

On the one hand, the distinction appears rather straightforward. However, we are not aware of it having been explicitly presented anywhere; hence this post.

On the other hand, a closer look reveals that the distinction is not as straightforward as it seems and that there is work to be done regarding how exactly to define it and what precisely its role is among other difficulties of AI evaluation.

# Synthetic Data and Empirical Data

As an illustration of the difference between synthetic and empirical data, consider the following pairs of examples:

1. **Math.** You want to test how good an AI is at mathematics.
   1. [Synthetic] You ask a high-school teacher for a math puzzle.
   2. [Empirical] You ask an engineer to describe the last calculation they had to do as part of their job.
2. **Social interactions.** You want to predict how an AI would behave if given access to a large social media platform.
   1. [Synthetic] You create a fictitious social network from scratch (perhaps by creating fake profiles, randomly assigning friend connections, seeding the network with LLM-written posts, and having LLMs play the roles of humans).
   2. [Empirical] You copy a part of real Facebook or Twitter, and see how the AI would behave there. (Or you unleash the AI on live social networks.)
3. **AI R&D.** You want to know how an AI would behave when deeply embedded into the R&D of an AI company.
   1. [Synthetic] You create a fictitious company, together with a fake version of its infrastructure, data, and everything else (likely with extensive LLM assistance), and observe what the AI does when deployed there.
   2. [Empirical] You get access to a real AI company, and create the testing environment based on its data.

Each pair contrasts two attempts to create a representative replica of a realistic deployment situation:

* **Empirical data**[[1]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnwq3ehbp8c9)[[2]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fn4z27laue6h6) about a situation is obtained directly from that situation, or from real-world situations very similar to it.
* **Synthetic data** is created artificially, without direct contact with what it is meant to resemble.

In practice, the synthetic vs empirical distinction is a spectrum, rather than a dichotomy. That said, many evaluations do lie at one of its extremes.

* A prototypical example of a synthetic evaluation is the famous example with [Claude Opus 4 blackmail](https://arxiv.org/html/2510.05179v1). This involved giving an AI the role of an email agent working for a fictional company; the entire setup was fabricated for the purpose of the test, rather than drawing on existing company structures directly. Similarly, the Apollo Research report [*Frontier Models are Capable of In-context Scheming*](https://arxiv.org/abs/2412.04984) involves environments made of a small number of hand-crafted files.
* A prototypical example of a fully empirical evaluation is re-running new AIs on prompts submitted by real users in the past. However, monitoring AIs during deployment and incident reporting can also be viewed as a form of evaluation of fully empirical data.
* An example of an evaluation *mostly* based on empirical data is [LURE](https://arxiv.org/pdf/2605.26438) (Live-Usage Replay Evaluations), which replays slightly modified agent trajectories from actual deployment and appends an evaluation prompt to the end.

And here are a few templates for generating further examples that lie in between the two extremes:

* An evaluation scenario that includes *N* documents, *K* of which are fully synthetic and *N-K* are fully taken from real-world data.
* Trying to create a replica of something real (like a company database), but instead of you yourself having access to the real data, you can only talk to your friend who has direct access, and they only have *T* hours to talk to you about this.
* Starting with something real that you have data about, but putting it into a new situation. (For example, like [when](https://arxiv.org/abs/2412.14093) Anthropic created a test scenario that pretended the company decided to retrain their AI to no longer be harmless.) The more improbable the new situation, the more synthetic it needs to be.

# Empirical data often don't exist; realistic synthetic evaluations are expensive

An interesting aspect of the synthetic-empirical distinction is that each approach has different strengths and weaknesses.

## Empirical evaluations have a coverage problem

The advantage of empirical data is that they make it affordable to create realistic test scenarios. We can create evaluations that very closely mimic the deployment situations from which the data was harvested, so the behavior of an AI in the resulting evaluation is likely very informative of the same AI's behavior in the corresponding deployment situation.

However, creating an empirical evaluation of any given deployment situation is only possible insofar as that situation, or a sufficiently similar one, has already happened (or happens as part of the evaluation).[[3]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnnq2o4re6p3g) Additionally, you need to be able to access the data—for example, the authors of this post would not be able to run an empirical evaluation of AI R&D in a frontier company, since that would require privileged access to the company's data, which we don't have.

The upshot is that empirical evaluations are inapplicable for evaluating how an AI would behave in situations that are too different from any situations that we have access to. Unfortunately, this rules out many of the situations where safety guarantees are needed the most, such as "an AI overseeing the development of its superintelligent successor" or "an AI obtaining decisive strategic advantage".

One way out of this problem would involve having a good understanding of how behavior in one situation generalizes to other situations or, more generally, understanding how AI doing X in situation Y should update us about its behavioral propensities in general (beyond the obvious "it will probably do X in situations that are very similar to Y").[[4]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnyy52rpe2kdk) Lacking good reasons to expect generalization, we should be cautious and operate under the assumption that safe behavior might fail to generalize to the highest-stakes situations.[[5]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fn1yhdoex5v0d)

In short, **empirical evaluations have a coverage problem:** For most of the scenarios relevant to existential risk, it is impossible to gather empirical data that would be necessary for creating an empirical evaluation of that scenario.[[6]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnyd4tj6abj1i)

## Realistic synthetic evaluations have an affordability problem

The advantage of the synthetic approach to evaluations is that it could, in principle, bypass the coverage problem—we can attempt to create a test version of any scenario.

The downside of this approach is that doing it well is hard, and doing it well for high-stakes situations might beunrealistically hard. More specifically, the key issue is that if we don’t have real-world data to draw on, making data sufficiently realistic to create an informative evaluation might require knowledge we don’t have and effort we can’t afford.

The smaller part of the problem is the straightforward cost of generating the amount of data the test environment needs. For example, if an email agent expects to see hundreds of emails in its inbox, somebody needs to write all of that text—and even if that "somebody" is an LLM, this will still be much more expensive than the empirical approach of re-using existing emails of a real user. As another example, if a robot equipped with a camera expects to see a video in a particular resolution, we need to produce that video somehow.

The bigger part of the problem is that we need the data to be *realistic,* and a big part of realism is consistency—both internal consistency of the data and external consistency with the scenario we are trying to posit. The data needs to respect all relevant regularities, laws, and logical constraints that apply to it (or at least, the ones that the AI being evaluated can notice as being violated).

For example, if we are fabricating hundreds of emails for a fake email assistant, we need to avoid obvious flaws like using inconsistent writing styles. But we also need to avoid less obvious flaws, like one email implying that the user was at home at a particular timewhile a different email claims they were abroad for vacation one hour later.

If the email assistant example doesn’t seem sufficiently daunting, imagine what this might look like if we tried to create a test version of some x-risk-relevant scenario. For instance, imagine we wanted to check how an AI would behave when asked to give detailed strategic advice to the US government during WW3, over the course of multiple days or weeks. And imagine the data that would need to be fabricated to make this setup convincing, rather than just an obvious wargaming exercise.

One reason why this problem is hard is that there might be constraints that the evaluator doesn’t think of at the time. (As a made-up example: there might be statistical patterns about when different types of users typically send emails, and these might be known to frontier AIs but not to the particular evaluator.) And even worse, the task of proactively thinking of flaws to avoid might be more difficult than the task of looking at data and noticing that something is off.

This could, in principle, be solved by iteratively inspecting the test scenario, identifying any flaws we notice, and trying to fix them. We are worried that for complex high-stakes scenarios, this process might require many iterations, and thus be extremely costly. This is what we mean when we say that synthetic evaluations have an affordability problem.

However, the problem might be more fundamental than just “this will require more iterations than we would like”. This is because there are scenarios where noticing inconsistencies is easy but generating consistent-looking data is hard: anything involving blockchain is an example, but more technical areas like mathematical proofs also come to mind. (For example, imagine testing how the AI would behave in a world where we have made lots of progress on automating science. Presumably, such a world should contain many papers that solve problems that haven’t been solved today. The proposal to “just iterate on noticing and fixing flaws in the test environment” would not be very helpful in addressing this problem.)

One might argue that blockchain and math research are quite divorced from the rest of the real world, and so the inability to create synthetic data isn’t that limiting. Whether that is true or not, we wouldn’t be too surprised to learn that there exist other domains that have a similar property (of being easy to check but hard to fake) while touching more parts of reality. As a possibly wrong but illustrative example, consider weather. This is famously chaotic, but also follows many regularities that need to be consistent. And data about weather leak into all kinds of other areas – say, live reporters on TV news, but also statistical patterns in things like attendance at various events. If we ever needed to fake this type of data, without realising that these types of regularities exist, we might inadvertently create many easy-to-notice flaws. (Well, easy-to-notice for somebody who knows about those regularities. Current AIs may not know them, but future ones might.)[[7]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fn5se8yzzgsou)

## The entanglement problem of synthetic evaluations

There is an additional problem with synthetic testing, which might cause the AI to become suspicious even if the test environment is seemingly flawless. Specifically, the AI might notice that everything is too "streamlined", much simpler and more regular than what it would expect to see in a real-world context.

This problem can be made more precise by using the concept of [**entanglement**](https://www.lesswrong.com/s/who8JB6EXwpSekqmN/p/nacz5tFK6wJ7NFqMp), i.e., the amount of information the AI has about its environment, which we introduced in an earlier post. In that post, we made a distinction between: (a) **minimum entanglement**, i.e., the minimum amount of information about the environment needed to solve a given task at at least a given level of performance; and (b) **actual entanglement**, i.e., the amount of information about the environment that the AI will actually have access to if it is trying to solve a given kind of task at at least a given level of performance.

Equipped with this concept, we can say that when the entanglement in the test scenario is too low—below the minimum entanglement, and more generally below the AI's expectation of what the actual entanglement should be—the AI should become suspicious that something is off. We expect that this potential source of suspicion will prove particularly tricky to root out, since creating high-entanglement environments seems inherently costly.[[8]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnj092nxak21q)

# Summary & parting thoughts

Data used for AI evaluations lies on a scale. On the one end, we have empirical data, which means “taken from real situations”. On the other end, we have synthetic data, which means “created without much contact with real situations”. Each of these comes with significant limitations. Empirical data has a coverage problem—you can’t get empirical data about something until something sufficiently similar actually happens. Synthetic data has an affordability problem—creating it requires understanding the rules governing the situation you want to test, and spending effort to catch all the inconsistencies and flaws that crop up. Each of these problems is very bad news for anybody planning to use AI evaluation to learn about unprecedented high-stakes scenarios, like those that will crop up around existential risk.

At the moment, it is unclear to us how exactly things work in between the two extremes. It is a common trope that “by combining the strengths of two approaches, we can avoid the pitfalls of each”. Our best guess is that this is false, and that a better way to think about it is like this:

Suppose you have a specific future scenario where you want to test an AI’s behaviour. This requires creating plausible inputs that the AI would get to see when deployed there. And this in turn requires generating some collection of data. Some subset of this collection will be available as empirical data, but because of the coverage problem, there will be a large remainder that cannot be obtained this way. All of this remaining data needs to be created synthetically, and is fully subject to the affordability problem of this approach.

In other words, yes, combining the two approaches helps a lot. But if it moves us from “creating this evaluation would cost 1000x our budget” to “creating this evaluation would cost 250x our budget”, that does not help much.[[9]](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fn77wn4whq6gm)

1. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnrefwq3ehbp8c9)**

   One might object that this definition of synthetic data is contrived, because every evaluation built with synthetic data (that tries to mimic some aspect of the actual world) is informed by some sort of prior knowledge about the deployment situations that the evaluation is supposed to stand in for or gather information about. However, this is where the choice of phrasing, data created without drawing on the specific examples of situations in which the AI might be deployed, comes into play. Synthetic data is based on human abstractions of deployment situations, whereas empirical data is based on specific examples. The more "lossy" the abstractions we use to construct synthetic data are, the less similar the evaluations constructed with this data are to the scenarios they are meant to represent (both in absolute terms and relative to evaluations based more on empirical data). This has implications for the informativeness of those evaluations, although while the direction of the effect is straightforward, the exact magnitude is more difficult to estimate.
2. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnref4z27laue6h6)**

   While this post is about AI evaluations, the concept of synthetic and empirical data is broader than that. As an example, consider a fight scene in a fantasy novel. This could be written by an author who knows nothing about swords, tactics, and armies – or rather, what they know they arrived at by thinking about it on their own. Or it could be written by a history geek (or an actual veteran soldier) who adapted a real battle into their fantasy world. The first one would be mostly synthetic, the second one mostly empirical.
3. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnrefnq2o4re6p3g)**

   For example, just building superintelligence and seeing what happens is a nice example of an empirical evaluation.
4. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnrefyy52rpe2kdk)**

   Of course, sometimes we can identify with high confidence the reasons for behavior, such as gaining resources in games in order to increase the chance of winning the game, but in most cases we don't understand what any given AI would want to do in various contexts.
5. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnref1yhdoex5v0d)**

   Two more reasons for this: First, empirical results show that safety/alignment training is rather brittle and is sensitive to rather small changes in the setting (see, e.g., [*Current safety training techniques do not fully transfer to the agent setting*](https://www.lesswrong.com/posts/ZoFxTqWRBkyanonyb/current-safety-training-techniques-do-not-fully-transfer-to)). Second, a strategically capable AI can reason about the chances that human evaluators would have access to the data to construct an evaluation mimicking a given deployment scenario, even if the two are indistinguishable to the AI. (This is similar to what we discussed in [our post on the cost of testing](https://www.lesswrong.com/posts/9cLQttpPTxogd2Gea/if-this-were-a-test-how-much-would-it-cost-1).)
6. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnrefyd4tj6abj1i)**

   A nice illustration of the coverage problem is in Richard Ngo’s [The King and the Golem](https://www.narrativeark.xyz/p/the-king-and-the-golem).
7. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnref5se8yzzgsou)**

   These additional considerations suggest that calling this “the affordability problem” is perhaps slightly wrong. The problem isn’t just cost. It’s also that making realistic synthetic data might sometimes require knowledge that the evaluator just doesn’t have at the time of creating the evaluation.
8. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnrefj092nxak21q)**

   For more details and examples, see the post [If This Were a Test, How Much Would It Cost?](https://www.lesswrong.com/s/who8JB6EXwpSekqmN/p/9cLQttpPTxogd2Gea), the original post about entanglement ([Entanglement Between an AI and Its Environment](https://www.lesswrong.com/posts/nacz5tFK6wJ7NFqMp/entanglement-between-an-ai-and-its-environment)), and the notion of deployment awareness ([Deployment Awareness Matters More Than Evaluation Awareness](https://www.lesswrong.com/s/who8JB6EXwpSekqmN/p/XP794SHDuXYfWLrvJ)).
9. **[^](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#fnref77wn4whq6gm)**

   The numbers 1000x and 250x are completely made up. They just feel more appropriate than assuming that we can make the whole problem go away by combining two inadequate approaches. It would be nice to hope that the problem of “creating sufficiently realistic evaluations” is solvable, but it might just not be the case.

  
  
[Discuss](https://www.lesswrong.com/posts/Mx2HzCnW7KaDoGzsB/synthetic-vs-empirical-evaluations-unaffordable-vs-useless#comments)
