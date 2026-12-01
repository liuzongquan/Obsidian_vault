---
title: "Should we put SPIs in the model spec?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 68
published: "2026-12-01T17:02:10+08:00"
link: "https://www.lesswrong.com/posts/BkXQABddbZiPvF4r6/should-we-put-spis-in-the-model-spec"
tags: ["模型规范", "SPI", "AI对齐"]
---

# Should we put SPIs in the model spec?

文章论证SPI倾向适合写入模型规范，并按Tillman清单分析其行为可用性。

[阅读原文](https://www.lesswrong.com/posts/BkXQABddbZiPvF4r6/should-we-put-spis-in-the-model-spec)

## 内容

I will argue that [SPI dispositions](https://www.lesswrong.com/posts/YAie7SxrB28ZksLvE/clr-s-safe-pareto-improvements-research-agenda-1) are unusually good material for a model spec according to [Tillman’s checklist](https://www.forethought.org/research/what-should-go-in-a-model-spec). By “SPI dispositions” I mean this bundle:

1. Be disposed to look out for SPIs in the appropriate situations.
2. Be disposed to propose SPIs to other decision-makers.
3. Be disposed to follow SPIs, e.g. if you agree to renegotiate after the initial negotiation, then do the first negotiation as if there were no fallback renegotiation.
4. Be disposed to avoid commitment races and locking out SPIs, e.g. making irreversible commitments that leave no room to agree a fallback later.
5. Be disposed to respond identically to threats against your surrogate goals.
6. Be disposed to respond identically to someone with a surrogate goal.

I recommend [What should go in a model spec?](https://www.forethought.org/research/what-should-go-in-a-model-spec) (James Tillman, 4 June 2026), which provides a checklist for deciding whether a trait belongs in a model spec. I will argue that SPI dispositions are unusually good material for a model spec according to Tillman’s checklist.

## Behavioural Usefulness

**(1) Does this quality make LLMs more predictable to ordinary users and developers?**

Mostly.

* My best guess is that agents behave more predictably when they possess SPI dispositions, because they are more likely to end up in Pareto-optimal equilibria. This is a small region of feasible solutions, and it's somewhat natural to understand this region given the agents values.
* Unfortunately, ordinary users and developers might not understand SPIs. The idea is recent and technical, and its motivation requires background in decision theory and bargaining.
* To keep SPI dispositions predictable, the spec should scope them clearly: they apply only when bargaining with other agents.

**(2) Is it useful to the public, by preventing users or by preventing LLMs from doing harm in current chatbot-like or agentic deployments?**

Yes.

* SPI dispositions make it less likely that negotiations between AI agents end in costly breakdowns, such as executed threats or wasted resources. It is hard to upper bound how harmful this could be.
* SPI dispositions wouldn’t necessarily make agents less likely to threaten one another. However, they would make those threats “safer”, i.e. they might “threaten” to send each other a particular string of tokens, <surrogate\_goal\_43278472893579815>.

**(3) Is it useful to the public in likely future settings?**

Tillman worries that model specs have inertia, so he wants them to hold up for future models. He talks about two properties:

1. **Scale-invariance.** You want the AI to have the trait even if it is superintelligent. But this applies to SPI dispositions — even superintelligent agents might fall into poor bargaining solutions, and SPI dispositions would avoid this.
2. **Translation-invariance.** Would you want the AI to have the trait regardless of what situation it found itself in? I think SPI dispositions mostly satisfy this: the “safe” in SPI means the improvement holds however the underlying bargaining would have gone, so the disposition doesn’t depend on the details of the setting.

**(4) Is some plausibly good behaviour or near-variant of some behaviour actually going to end up prohibiting or injuring some beneficial deployment?**

If we train an agent with, say, concern for animal welfare, then this might undermine our ability to use the agent as an impartial judge — it would favour a defendant who broke the law to promote animal welfare. Would SPI dispositions have a similar effect? Probably not. SPIs wouldn't interfere with our ability to use the agent impartially, because there are impartial SPIs.

There might be some deployments which would be injured by SPI dispositions (e.g. blackmail) but it's unclear if this would include any beneficial deployments. My guess is any tradeoffs are worth it.

## Accountability and Evaluability

**(5) Is the quality the kind of thing a third party could check?**

Mostly.

* It’s an objective, formalisable property of a behaviour.
* If you had two different experts read the description of SPI dispositions, they would largely agree about whether some behaviour was compliant or non-compliant.
* Unfortunately, there aren’t many experts who are familiar with SPIs, so this might not be easy for third parties to evaluate. But my guess is that you could train an LLM judge whatever.
* Generic challenges for evals (e.g. eval-awareness, distribution drift) would also apply here.

**(6) Does it create a useful whistleblowing affordance?**

Probably not.

* Most employees wouldn't be familiar with SPIs, and wouldn’t find it morally repugnant to train an AI which violated SPI dispositions.
* It might be not incriminating to train an AI which lacked SPI dispositions (e.g. negotiating more aggressively with agents with surrogate goals), because this could be explained away via weird LLM generalisation.
* There wouldn't be public outcry or legal risk from failing to train SPI dispositions.

**(7) Does it permit more informed experiments on how particular AI training targets generalize?**

Maybe? Here are informative experiments:

* Train an agent to possess SPI dispositions in one domain (e.g. formal games) and see if that generalises to other domains (e.g. real-life interactions).
* Train and agent to possess SPI dispositions. Does this generalise to other prosocial drives (desirable)? Does this generalise to exploitability to hard bargaining (undesirable)?

## Coordination and Common Knowledge

**(8) Does it promote debate and discussion?**

Probably a little? I think SPIs aren’t well-known, so it would be good if they were in the model spec to open a wider societal conversation about how we want AI agents to negotiate with each other. That said, there may be downsides to making more salient some negotiation tactics.

**(9) Does this quality establish a defensible Schelling point, such that it is likely to be broadly attractive to many actors in the future?**

Several features of SPIs make them a natural Schelling point for negotiations:

1. They are the most well-known solution to the general problem that negotiations can badly wrong.
2. The definition is mathematically natural, and relies on widely used concepts like “Pareto improvement”.
3. They don’t rely on probability distributions over how the bargaining will go, just on the possible outcomes.

On the other hand, there is the [SPI selection problem](https://www.lesswrong.com/posts/qwkKAA9NtrEiYB83E/when-are-safe-pareto-improvements-individually-rational#Concluding_thoughts_on_SPI_selection) — there are usually many possible SPIs, and different SPIs favour different parties. If each side holds out for the SPI that favours it most, choosing an SPI becomes a new bargaining problem, which can break down in the same way. So SPIs may be a Schelling point as a kind of solution, without any single SPI being a Schelling point.

**(10) Does including this behaviour forestall future conflict, when model specs become more contested, by cooperating in advance?**

Definitely yes.

* This is exactly the motivation of SPIs, and the strongest reason to include them in the model spec. They are designed to forestall conflict between agents, and publishing them is a cooperative move between developers/users.
* If one company adopts SPI dispositions in their model spec, then that incentivises other developers to do the same.

**(11) Can the inclusion of the quality within a model spec be defended using public reason, in ways that are comparatively indifferent between substantive worldviews?**

Mostly.

* I find the arguments convincing, and I'm a normal guy.
* No party is made worse off when they adopt the SPI dispositions, so you should be keen on them regardless of your utility function or bargaining style.
* That said, the arguments have not been subjected to widespread scrutiny, so perhaps other people find the arguments less persuasive than I do. Perhaps other people disagree with modelling assumptions, e.g. that agent preferences can be characterised by partial orders.
* Or perhaps people disagree that we should be thinking carefully about negotiation whatsoever, instead of acting out of careless intuition.

Overall, I feel pretty confident about our ability to defend SPI dispositions in the public square.

## Trainability and LLM Psychology

**(12) Does the quality drag along a good textual prior?**

Tillman worries that the [Persona Selection Model](https://www.lesswrong.com/posts/dfoty34sT7CSKeJNn/the-persona-selection-model) might constrain what traits to include. That is, a trait is better to include if it’s correlated with other desirable traits in the “textual prior”, and worse to include if it’s correlated with other undesirable traits. For example, corrigibility might be desirable by itself, but might be correlated with undesirable traits (e.g. cowardice, subservience, moral thoughtlessness), weakening the case for including it.

It’s unclear about SPI dispositions, and I would welcome more research. Intuitively, a person with SPI dispositions seems like a wholesome, prosocial type: a mediator, a lawyer, a smart negotiator who has thought carefully about how to interact with others. On the other hand, surrogate goals have no textual prior, so it’s unclear what they would drag along.

**(13) Is this quality robust to likely near-misses?**

This is my main worry. Many near-misses would fail back to the default behaviour, e.g. if the agent fails to notice an opportunity to SPI, then it will bargain as it would have anyway. However, there are more worrying near-misses:

* The agent proposes fallbacks but bargains harder once one is agreed.
* The agent learns “avoid breakdowns” instead of “make breakdowns cheap”, so it concedes too easily gets a worse deal.
* The agent responds more strongly to threats against its surrogate goal than to threats against its real goals, so the agent is more susceptible to threats.

It would be worthwhile explicitly thinking about near-misses and training against them.

**(14) Is the quality the kind of thing that an LLM can actually execute upon effectively? Or is the quality the kind of thing the LLM won’t actually be able to do, because of how it is situated?**

Tillman worries: *When one gives an LLM a command it cannot carry out, then one is plausibly teaching it that one’s commands are, in general, the sort of thing that might be impossible or unreasonable.*

Mostly SPIs are fine.

* It's within an agent's control to propose and follow SPIs. They can do this unilaterally.
* However, the agent might do this more effectively if the other parties also had SPI dispositions, or if they had transparency/commitment tools.
* Commands like “avoid bargaining breakdown” is a kind of fake guardrail that Tillman warns about. A single agents can't ensure that in all situations with all parties.

**(15) Is the quality a principle, that – if we suppose high levels of moral reflection and systematization on the part of the LLM – meshes poorly with other parts of the model spec, or might be mutually exclusive with them?**

This is poorly understood, and we have some reasons to expect that SPI dispositions might not be reflectively stable. For example, agents with surrogate goals might try to remove them, because this make threats against those goals less likely.[[1]](https://www.lesswrong.com/posts/BkXQABddbZiPvF4r6/should-we-put-spis-in-the-model-spec#fnhdstpnww32g) Or they might try to keep the surrogate goals secret from other agents, which would undermine their effectiveness. That said, I’m somewhat optimistic we can build agents with reflectively stable SPI dispositions.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796113440/lexical_client_uploads/mms6nnjrtx0eg81zuxui.png)

1. **[^](https://www.lesswrong.com/posts/BkXQABddbZiPvF4r6/should-we-put-spis-in-the-model-spec#fnrefhdstpnww32g)**

   See [Separation from hyperexistential risk](https://www.lesswrong.com/w/separation-from-hyperexistential-risk) (Eliezer Yudkowksy, 2017).

   > One seemingly obvious patch to avoid disutility maximization might be to give the AGI a utility function  where  says that the absolute worst possible thing that can happen is for a piece of paper to have written on it the SHA256 hash of "Nopenopenope" plus 17. Then if, due to otherwise poor design permitting single-bit errors to have vast results, a cosmic ray flips the sign of the AGI's effective utility function, the AGI tiles the universe with pieces of paper like that; this is no worse than ordinary paperclips. Similarly, any extortion against the AGI would use such pieces of paper as a threat.  then functions as a honeypot or distractor for disutility maximizers which prevents them from minimizing our own true utility.
   >
   > This patch would not actually work because this is a rare special case of a utility function [*not*](https://www.lesswrong.com/w/consequentialist-preferences-are-reflectively-stable-by) being [reflectively consistent](https://www.lesswrong.com/w/reflective-consistency). By the same reasoning we use to add  to the AI's utility function  we might expect the AGI to realize that the only thing causing this weird horrible event to happen would be that event's identification by its representation of  and thus the AGI would be motivated to delete its representation of  from its successor's utility function.

  
  
[Discuss](https://www.lesswrong.com/posts/BkXQABddbZiPvF4r6/should-we-put-spis-in-the-model-spec#comments)
