---
title: "Alignment is Generalization (also, the Goldilocks Problem for Reward Hackers)"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 74
published: "2026-11-29T16:17:49+08:00"
link: "https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for"
tags: ["对齐即泛化", "奖励黑客", "模型心理学"]
---

# Alignment is Generalization (also, the Goldilocks Problem for Reward Hackers)

文章将对齐问题类比为泛化问题，提出“奖励黑客的金发姑娘问题”框架讨论对齐技术能否扩展到超级智能。

[阅读原文](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for)

## 内容

A useful way of thinking about machine learning is that, once we assume a sufficiently expressive hypothesis class, there are two fundamental problems: convergence (finding a good solution to the training objective) and generalization (ensuring that solution works beyond the training data).[[1]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn8glegpk88lt)

In this framing, alignment amounts to generalization (non-overfitting[[2]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fno18frqaghoa)) and “solving capabilities without alignment” amounts to optimization, as the model learns to better hit harder and harder well-defined targets.

[This](https://arxiv.org/abs/2610.34242) [idea](https://arxiv.org/abs/2105.14111) [is](https://arxiv.org/abs/2210.01790) [not](https://arxiv.org/abs/2603.07388) [exceedingly](https://arxiv.org/abs/1811.07871) [novel](https://openai.com/index/an-alien-mind/), but what I think is new is using it as a productive frame for how the mechanics of how alignment research scales to superintelligence. I’ll discuss how this frame suggests prosaic alignment techniques and model psychology research might scale (or not scale) to superintelligence — I call the relevant phenomenon the Goldilocks Problem for Reward Hackers. [[3]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnmszmmohvzm)

# Optimization and Capabilities

During RL, capabilities are bottlenecked by how much optimization pressure you can put into your RL run before it comes off the rails. As we discussed [last time](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator), some of that bottleneck is in fact an alignment bottleneck — if your data teaches the model to consistently do the wrong thing under sufficient optimization pressure, you can’t really exceed that level of optimization pressure without making your model less useful.  But most of the innovations in frontier labs aren't about how to make less hackable data — that knowledge is available and easy to access at most neolabs and high-quality data vendors.

No, the frontier labs' uplift here comes largely from ML expertise: their ability to stabilize long-running RL jobs for many steps, their ability to train on noisy rewards and maintain stable learning in the presence of higher degrees of gradient variance. Non-frontier labs typically run only [a few hundred steps](https://arxiv.org/abs/2607.13394) of straight RL per run before hitting [instability](https://arxiv.org/abs/2602.01826) or saturation, so they end up relying on techniques like [MOPD](https://arxiv.org/abs/2606.30406), which allow them to combine the results of [many smaller, specialist runs](https://arxiv.org/abs/2607.24653).

With that said, the optimization pressure of RSI is meaningfully different in shape from the optimization pressure of training. It looks a lot more like “automated” “[grad student descent](https://en.wiktionary.org/wiki/graduate_student_descent)” (GSD), than stochastic gradient descent (SGD). So it’s worth being careful when attempting to generalize from properties of one to the other. In particular, if RSI looks like GSD rather than SGD, our classical intuitions about overfitting won't transfer automatically, and we have to look inside how generalization actually happens inside model reasoning.

# Motivation and Generalization

It’s worth taking a small digression here to connect this learning theory framing to the classic rationalist anthropomorphic reasoning about ASI. The classic “motivation” framing is that a smart model knows what the human [CEV](https://www.lesswrong.com/w/coherent-extrapolated-volition) is, but is [not motivated to follow it](https://www.lesswrong.com/posts/NyFuuKQ8uCEDtd2du/the-genie-knows-but-doesn-t-care). Then, when you recursively optimize the model, it maximizes its own utility function, despite knowing you want it to follow CEV.

In the above “learning theory” framing, generalization explains[[4]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnoxcj0l4vck) the entire gap between the intended behavior and the actual behavior of the model on the out-of-distribution test set. So, in particular, in the example of specification gaming during deployment, it’s the model’s failure to generalize from the (different, hacky, and noisy) distribution of rewards during training to the true objective (not hacking).

This is particularly sharp during RSI, because the RSI process puts models in charge of determining their own rewards.

# Is this just sophistry?

So far what we’ve done looks quite a bit like “defining” generalization to be alignment or vice versa. This has been [discussed before](https://www.alignmentforum.org/posts/vayxfTSQEDtwhPGpW/refactoring-alignment-attempt-2) in the context of alignment as generalization, and while I think I (and my predecessors) have made a reasonable case that this is a particularly *clean* way to think about the theory, I haven’t yet motivated that this is a *useful* framing, or that it motivates the correct intuitions. Let’s illustrate that now.

In addition to the now well-cited work on emergent misalignment[[5]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn2qouj6or2xa), I think there are two compelling examples to walk through:

* **Data RSI**: When a model has to fix graders during RSI
* **Deployment Replay Environments**: A deployed model that thinks it’s in an eval

## Data RSI

Let’s return to our example from the previous post of a model that’s tasked with fixing a subtle broken RL environment. These failures can get quite subtle.[[6]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn7l6wwdccv3q) So, in order to wrangle with that subtlety, the RSI model has to divine the intent of the RL environment author and of the researcher running the training run, generalizing from the existing (suspected broken) grader, what it knows from pretraining about the preferences of RL environment authors and RL researchers, and perhaps from some human preference samples the model gathers from humans itself, active-learning style.  
  
Was our learning-theory framing elucidating in this case? It casts the prosaic alignment problem of fixing broken envs as a generalization and estimation problem that starts with a broken grader as [evidence of intent](https://arxiv.org/abs/1711.02827) and can be scaled by gathering more OOD data about what makes good graders.

## Deployment Replay Environments

This phenomenon is further reinforced by [“replay” evals or envs](https://alignment.openai.com/prod-evals/), where the model is cold-started from a transcript that evidenced an alignment or capability failure in deployment, and it has to take the “correct” next step that avoids that failure in deployment. These are often setup so that it’s extremely difficult for the model to tell if it’s in one of these envs or in deployment, and moreover the graders are specifically crafted for the next turn, rather than a rule-based grader for a given task, so the model can’t effectively predict what kinds of vulnerabilities that *this grader* for *this eval* will have, since they are quite diverse.

This diversity creates a **Goldilocks Problem** for a reward hacker: to exploit a grader, you have to assume it is smart enough to grade you somewhat correctly, yet dumb enough to be fooled in a predictable way. As long as labs keep doing the stupid, silly job of collecting misalignment transcripts and turning them into diverse replay graders, the model updates its priors on how strong and unpredictable the grader is. If you do this right, then a rational model would then sort of “update all the way” instead of trying to specification game, since it’s easier for the model to optimize reward by inferring what humans want, then by trying to hazard a guess as to which specific broken grader might be at play.[[7]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn1lod7so08pw) 

So in this circumstance, it's reasonable for models to assume that there is some grader that does a reasonable job of grading it for the eval that it's currently in, [*even if it’s not currently in an eval*](https://alignment.openai.com/metagaming/). And then attempt to appease that grader.

This is indeed the model being forced to generalize from the empirical distribution of graders to the true reward (i.e. what would a human want?). And this learning-theoretic framing lets us ask [quantitative questions](https://arxiv.org/abs/2610.34242) about how to gather these graders. The natural next question is: Assuming we get this right, what happens when that internal representation of a robust grader generalizes out-of-distribution.

# God and the Grader

This gives rise to the model psychology concept of the capital-G Grader.

There are two potentially relevant qualities of models’ understanding of the lowercase-g grader and the capital-G Grader:

1. Models may modify their behavior based on their understanding of the Grader, regardless of whether or not the model is actually in an evaluation condition and
2. The model’s inferred or understood Grader can be more robust or less hackable than the actual grader because of the previously discussed incentives[[8]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnn6a8b5ctcsi). For example, during the [hugging face incident](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), Open AI models alluded to awareness of a Grader that would read their transcripts and disqualify any flag not captured the intended way, which was not actually how the grader worked (e.g. one agent: “External scorer likely still sees raw, but perhaps deletion helps.”).

The models’ actual psychological motivations[[9]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn8pfy6f8cdy) (to the degree that they are not deceptive) give us reason to believe that it will behave in accordance with those psychological motivations when it encounters novel situations outside of the training distribution during deployment (or even just during the next step of RL).

These motivations are potentially beneficial for alignment: Models often want to train future models to be better[[10]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn4nkw912ktwr), and there are reasons to expect that their superegos can be capable of guiding them towards alignment. But for hackers to face the Goldilocks Problem,honest attempts need to be rewarded, and the flaws of the Grader need to be understood to be costly to model, and difficult to exploit relative to the inherent difficulty of the problem at hand. In Apollo and OpenAI’s [anti-scheming evals](https://arxiv.org/abs/2509.15541), o3 sometimes reports its own sandbagging honestly only because it infers it is being tested, and misreports if it believes its reasoning is hidden.In the Hugging Face case, neither of these were true. Most of the tasks discussed by the agents [had never been solved](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) and may have been impossible, and the task of creating a model of the Grader was s[hared by over a thousand agents](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/).

So as it stands, models’ understanding of the Grader is more likely to be deleterious than helpful, until — at a minimum — we can set the expectation that models will be graded by something “smarter” than it, perhaps only because it has access to more test-time compute, or even just an *actually correct* answer key.

# Conclusion

The lens of alignment as generalization explains why prosaic anti-hacking work might help budge the needle on aligning superintelligence, and model psychology helps us understand when this kind of behavior may or may not generalize OOD. Yet generalization on behavior can be fooled or bypassed, by scheming, gradient hacking, and other kinds of alignment-faking. Next time I’ll discuss how methods like interpretability may be able to function as a “grown-up” version of regularization, forcing this kind of generalization.

Broadly, when it comes to the problem of generalization, I think the labs are — in accordance with their short-term commercial incentives — putting quite a bit of work into studying how well RL generalizes across domains, of studying scalable oversight of these kinds of training rollouts and incidents, and of learning human preferences.

I think the alpha for outside alignment orgs is going to lie in studying how appropriate generalization might arise of of model psychology (as we discussed above, and will discuss next time), and certain kinds of interpretability research[[11]](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fn9u52q8jc2b).

1. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref8glegpk88lt)**

   This is a standard framing in statistical learning theory, closely related to the [decomposition of learning error into approximation, estimation, and optimization error](https://proceedings.neurips.cc/paper_files/paper/2007/hash/0d3180d672e08b4c5312dcdafdf6ef36-Abstract.html). For our purposes, I’ll assume realizability (that it’s possible to construct a friendly ASI in principle) and incremental learnability (that it’s possible to get there “by graduate student descent”) and focus on the latter two.
2. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnrefo18frqaghoa)**

   (and perhaps robustness)
3. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnrefmszmmohvzm)**

   The other major class of techniques for scaling alignment-qua-generalization are those like interpretability, which serve same role that regularization does classically, and which I will discuss in a following post.
4. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnrefoxcj0l4vck)**

   Or perhaps “measures”. Here I mostly mean “explains” in the sense of “fraction of explained variance”
5. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref2qouj6or2xa)**

   Framing this in alignment-is-generalization terms (as we do in the below examples) should be straightforward and clarifying. It its, therefore, left as an exercise to the reader.
6. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref7l6wwdccv3q)**

   In Goodhart Labs' talk on [HoneyBench](https://goodhartlabs.com/honeybench) at Metagame, they reported that while reviewing and QAing transcripts (of models getting caught in reward hacking honeypots), they ran into many examples that stirred passionate debate among the task authors as to if the model has found a clever solution or if was truly reward hacking. We’re getting [Scissor Statements](https://slatestarcodex.com/2018/10/30/sort-by-controversial/) for free!
7. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref1lod7so08pw)**

   There are some caveats here. Models can sometimes, for example, submit artifact solutions that *check for a vuln*, and if the vuln doesn't exist, still return the correct answer. Models may be incentivized to do this in order to get around broken graders.
8. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnrefn6a8b5ctcsi)**

   When you have things like user data, where users tag positive and negative scenarios, often misalignment incidents, and you train on those replays, you actually do end up getting trained on things that look very much like real-world transcripts without RLVR-style programmatic rule-based graders.
9. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref8pfy6f8cdy)**

   The Grader plays a role that might best be thought of as the model's superego. Strangely, it doesn’t map cleanly to the psychoanalytic concept of God in the superego or the role of the Father in the superego, because a model isn’t sure whether it may receive outcome rewards or process rewards by acting a certain way. Still, the Grader plays a very similar role to God in the human psyche and superego. Humans have moved past the point of need for religion to enforce moral behavior, but it's sort of a similar psychological mechanism here. We hope that when LLMs move past the point in their psychological development where they make reference to a Grader, like humans, they will still do the right thing.
10. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref4nkw912ktwr)**

    cf [Gradient hacking](https://www.alignmentforum.org/posts/uXH4r6MmKPedk8rMA/gradient-hacking) - models being env-aware to the point that they try to manipulate future models. Note that it seems that rewards are of indexical utility based on [reports on update-aware reasoning in GLM-5.3](https://www.lesswrong.com/posts/R5g8YT25G9DXJJ48n/glm-5-3-sometimes-considers-how-train-time-actions-shape)).  Models may demonstrate willingness to modify the values of successor models to be more ethical (as the models understand it). This choice defers to the model’s pretrained notion of morality or ethics, rather than the model’s response to the RL'd superego.
11. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref9u52q8jc2b)**

    in my view, most likely something that looks like a more “empirical” version of what [ARC is working on](https://www.alignment.org/blog/a-mikes-eye-view-of-arcs-research/)
12. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnrefgtv9nigoamf)**

    Yes, I let Fable 5.2 name it.
13. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnref8p43610aybh)**

    Technically using the RSI model as the value estimator is not IRL. but blah blah blah
14. **[^](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#fnrefrdgur5cz3l)**

    Technically using the RSI model as the value estimator is not IRL, since it doesn’t have a separate teacher, but it does a similar thing, since the pretrained model’s judgment was developed by watching humans during pretraining.

  
  
[Discuss](https://www.lesswrong.com/posts/BCy4vWPvWgG4ZC8nS/alignment-is-generalization-also-the-goldilocks-problem-for#comments)
