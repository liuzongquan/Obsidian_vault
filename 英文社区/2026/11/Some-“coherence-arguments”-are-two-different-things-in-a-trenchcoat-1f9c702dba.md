---
title: "Some “coherence arguments” are two different things in a trenchcoat"
source: "AI Alignment Forum"
category: "英文社区"
score: 78
published: "2026-11-02T22:13:16+08:00"
link: "https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a"
tags: ["连贯性论证", "AI对齐", "偏好一致性"]
---

# Some “coherence arguments” are two different things in a trenchcoat

文章区分三类“连贯性论证”，指出追求自洽与只关心长期结果的压力应分开讨论。

[阅读原文](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a)

## 内容

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793627451/lexical_client_uploads/sj33byxm1hqae3djfzhf.png)

[The “two kids in a trenchcoat” trope](https://knowyourmeme.com/memes/two-kids-in-a-trenchcoat), in case you haven’t heard of it. Image sources: [1](https://tvtropes.org/pmwiki/pmwiki.php/Main/TotemPoleTrench), [2](https://www.reddit.com/r/BoJackHorseman/comments/1e1e97t/i_wish_the_show_ended_with_revealing_vincent/)

## tl;dr

I go through three “coherence arguments”, related to (1) market competition, (2) AI self-reflection and self-modification, and (3) AI training algorithms. I argue that each of these implies a pressure for (something like) “being self-consistent”, and also a pressure for (something like) “only caring about long-term eventual outcomes, with ruthless indifference to anything else”. But the latter pressure tends to be weaker and/or more contingent than the former. So it's bad to lump them together and call them by the same name.

# 1. An example “coherence argument” that I’ll focus on for most of the post

I’ll talk about two other “coherence arguments” at the end (§6), but let’s start with the one based on market competition:

> In a stock market, people with circular preferences will systematically transfer money to those without circular preferences. For example, if I think I’m winning every time I trade A for B, and B for C, and C for A, then someone can just siphon off as much money as they like from me by repeatedly offering me deals that each look good to me in isolation, but in aggregate comprise a Dutch book against me.
>
> Now, that’s the case of circular preferences, but the core idea here goes well beyond just that. More broadly, over time, more and more of the wealth will wind up in the hands of those whose behavior is “coherent” (in some sense), and less and less of the wealth in the hands of those whose behavior is not. So over time, the market should be dominated by the former, not the latter, other things equal. And so when we look at the market later on, we’ll mostly be seeing self-consistent goal-directed behavior.

# 2. My headline claim

Everything in those paragraphs above is technically correct (“the best kind of correct”), but I will argue that it’s often taken to encompass two different phenomena wearing a trenchcoat. In one of them, people wind up with a smaller fraction of the wealth *on purpose*: they’re forgoing some wealth in exchange for something else that they wanted more. In the other, people wind up with a smaller fraction of the wealth *by accident*.

The argument above applies equally to both: the argument only cares about people’s behavior, not their motivations.

(Indeed, the argument would apply equally well to a market of mindless trading algorithms that have no motivations at all.)

But the two phenomena tend to play out in very different ways—in particular, one is generally a much stronger effect than the other.

Indeed, for all three “coherence arguments” in this post (§1 above, plus two more in §6 below), we wind up with (loosely speaking):

* a *strong* pressure for (something like) “doing well by your own lights”, or “acting like you have self-consistent desires”,
* a *weak or contingent* pressure for those desires to be more specifically long-term “goal-directed” / “consequentialist”—i.e., concerning what outcomes will ultimately happen in the future
  + …as opposed to, say, “a desire to always act with integrity in the moment”, or even “a myopic desire to spin around in circles right now”.

Thus these “coherence arguments” are not *wrong*, but they are *pedagogically dicey*—a recipe for confusion, especially via accidental conflation of the strong effect with the weak effect.

(And in the AI risk context, it’s the weak effect that matters for ruthless power-seeking, incorrigibility, and all the other aspects of instrumental convergence.)

We should stop talking like that. Instead, we should take the trenchcoat off and talk about its two component phenomena separately, and refer to them by different names.

**Game-plan for the rest of the post:** I will go through the two component phenomena in §4, and then why it’s so hazardous to lump them together in §5, and finally zip through two more “coherence arguments” in §6 and why they suffer from this same issue.

…But first, if anyone cares, how did I come to write this post?

# 3. (Backstory of this post)

I just had a [long argument](https://www.lesswrong.com/posts/NxF5G6CJiof6cemTw/coherence-arguments-do-not-entail-goal-directed-behavior?commentId=qNay5RkyPhGrFEfJm) with [@habryka](https://www.lesswrong.com/users/habryka4?mention=user) about whether the title of [@Rohin Shah](https://www.lesswrong.com/users/rohinmshah?mention=user)’s [“Coherence arguments do not entail goal-directed behavior” (2018)](https://www.lesswrong.com/posts/NxF5G6CJiof6cemTw/coherence-arguments-do-not-entail-goal-directed-behavior) is good (my position) or bad (his position). Alas, I kept misunderstanding Habryka until he quit in frustration before we resolved it. But I *think* I finally get where he’s coming from?

I think his position is something like (my words):

> For example, take that market competition argument in §1 above. It’s “a coherence argument”. And it “entails goal-directed behavior”. So obviously, the sentence “Coherence arguments do not entail goal-directed behavior” is misleading. Why on earth are you being so dense?

That’s fair! I was indeed being dense! (And for the record, I concede on the question of Rohin’s title.)

Why was I being dense? Because it’s a position grounded in a conceptual framework where we’re OK with lumping the two things together under one trenchcoat,[[1]](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fn62p2u4nui4h) and my brain was so opposed to that framing, that it refused to even entertain it as a possibility—even while Habryka kept repeating it in increasingly clear and exasperated ways.

More broadly, I’ve felt for years like there’s something amiss in how certain people (especially [@Eliezer Yudkowsky](https://www.lesswrong.com/users/eliezer_yudkowsky?mention=user) and Habryka) think and talk about “coherence”. But I’ve failed to pin down exactly what it was. Maybe this is part of it? (Either way, many thanks to Habryka for his time and energy.)

# 4. The two things wearing a trenchcoat

## 4.1 “Thing A” is about market participants who wind up with a smaller fraction of the wealth *by mistake*

For example, a person might buy every trade in a Dutch book, feeling like each trade is individually a good idea. Then at the end of the day, whoops, where did all my money go?

This phenomenon is important, and the term “coherence” is obviously appropriate for describing it. Indeed, that person is being so incoherent that there might not even be an answer to the question of “what they want”. But it’s usually safe to assume that they didn’t want to lose their money and get nothing in return.

## 4.2 “Thing B” is about market participants who wind up with a smaller fraction of the wealth *on purpose*

These are people who know what they’re doing, and are happy to be doing it. I offered a silly example long ago in [“Consequentialism & corrigibility” (2021)](https://www.lesswrong.com/posts/KDMLJEXTWtkZWheXt/consequentialism-and-corrigibility):

> For example, [the first (Yudkowsky) post](https://www.lesswrong.com/posts/RQpNHSiWaXTvDxt6R/coherent-decisions-imply-consistent-utilities) mentions a hypothetical person at a restaurant. When they have an onion pizza, they’ll happily pay $0.01 to trade it for a pineapple pizza. When they have a pineapple pizza, they’ll happily pay $0.01 to trade it for a mushroom pizza. When they have a mushroom pizza, they’ll happily pay $0.01 to trade it for an onion pizza. The person goes around and around, wasting their money in a self-defeating way (a.k.a. “getting money-pumped”).
>
> That post describes the person as behaving sub-optimally. But if you read carefully, the author sneaks in a critical background assumption: *the person in question has preferences about what pizza they wind up eating*, and they’re making these decisions based on those preferences. But what if they don’t? What if instead they’re an *asshole restaurant customer who derives pure joy from making the waiter run back and forth to the kitchen?!* Then we can look at the same behavior, and we wouldn’t describe it as “getting money-pumped”, instead we would describe it as the skillful satisfaction of the person’s own preferences! They’re buying cheap entertainment!

This “asshole restaurant customer” is the same thing as a guy who spends some of his money on fancy parties rather than reinvesting it in the stock market. Over time, other things equal, he will own an ever-smaller share of the total market.

Going one step further, that fancy-party guy is in the same category as a person who (metaphorically) “spends money” (accepts an opportunity cost of future wealth) to divest from unethical companies, or to Live According To Principles, or whatever else.

Now, Thing B is an important phenomenon. But how should we refer to it? Is it *“an aspect of the coherence argument in §1”*? Or is it *“a separate thing happening in parallel to the coherence argument in §1”*? (As in, [“the market selects for more things than just coherence.”](https://www.lesswrong.com/posts/NxF5G6CJiof6cemTw/coherence-arguments-do-not-entail-goal-directed-behavior?commentId=J9tMCQLHpFrCXxdjn)) I’m not sure. It seems that different people would answer differently. But I’m confident that Thing B is at least sometimes lumped in with Thing A under the heading of “coherence arguments”. And that lumping is what I’m objecting to in this post.

(My own opinion is: if we’re talking about Thing B by itself, we should NOT use the term “coherence argument”; I prefer: [“The External Competition Argument For Pure Long-Term Consequentialism”](https://www.lesswrong.com/posts/bnnKGSCHJghAvqPjS/foom-and-doom-2-technical-alignment-is-hard#2_8_2_I_m_more_bullish_on__impure_consequentialism_). More in a footnote → [[2]](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnptj2aghz94).)

# 5. Why do I feel so strongly that we need to take the trenchcoat off?

It’s not that it’s *wrong* to lump them together; like I said, the argument at the top is technically sound.

The problem is that one of the effects is way stronger than the other. By conflating them, it’s far too easy to get mixed up and make [motte-and-bailey](https://en.wikipedia.org/wiki/Motte-and-bailey_fallacy)-type mistakes. In particular:

## 5.1 “Solving for equilibrium”: often a good starting point for Thing A, but rarely for Thing B

Thing A is often *decisive* in the real world: The stock market today does not in fact have big obvious arbitrage opportunities, and most stock market assets today are in fact controlled by people who make important investment decisions in a way that hangs together in a self-consistent and non-Dutch-bookable way. Etc. Not every obvious inefficiency is profitably exploitable (see [*Inadequate Equilibria* (Yudkowsky 2017), §2](https://equilibriabook.com/an-equilibrium-of-no-free-energy/)), but the exploitable ones do tend to get rapidly exploited.

So for Thing A, “solving for equilibrium” is generally a good starting point for making real-world predictions.

By contrast, Thing B is not very decisive in the real world. If you “solved for equilibrium”, you would guess that almost all wealth in the world should belong to people who never spend money just for fun, and never divest from unethical companies, and never do anything else that trades off against maximally growing their wealth. And that’s obviously not the case. If you have enough billions of dollars, [it’s actually hard](https://neal.fun/spend/) to spend a large fraction of it—but boy, some people try, for [better](https://coefficientgiving.org/research/increasing-our-2026-allocation-to-givewells-recommendations-to-1-billion/) or [worse](https://www.telegraph.co.uk/news/worldnews/1337212/Prince-Jefris-shame-goes-under-the-hammer.html).

(Thing B is definitely a nonzero effect! E.g. I’d bet that most wealth in the world belongs to people who have a higher-than-average desire to accumulate wealth in the long-term. And if not for the Gates Foundation, Bill Gates would be the 2nd richest person in the world instead of the 16th.)

Why can’t you “solve for equilibrium” for Thing B? Well, Thing B is real, but it’s often a small, gradual effect that gets buried under the much larger churn of wealth from income, entrepreneurship, inheritance, and so on.

By contrast, Thing A is not (centrally) a small effect that needs years to compound. If some hedge fund is running ten automatic trading algorithms, and they’re collectively Dutch-bookable, then this situation will probably not last for even a day. The algorithms will either get turned off the easy way (the hedge fund notices the problem), or the hard way (whoops, no more hedge fund).

Thus we see how the trenchcoat is hazardous. People might intuitively think about Thing A, and thus assume coherence arguments are strong and fast, and that you can more-or-less “solve for equilibrium” in practice. And then maybe later they’re talking about Thing B, and they default to those same intuitions, when they don’t apply.

## 5.2 Applicability to AI

The Thing A argument predicts that, assuming market competition, future powerful AIs will act as if they have self-consistent desires, and not make mistakes by their own lights. This is indeed true. But also obvious. In fact it’s overdetermined—we don’t even need to assume market competition (see §6 below).

What about Thing B?

In the AI domain, for an example of Thing B, consider competition between AIs that only care about eventual future outcomes, pursuing them with ruthless, sociopathic, calculated efficiency, versus AIs that care about what happens in the future, but also care about “acting ethically in the moment” (by some definition). The latter AIs would be metaphorically “spending money” (forgoing opportunities to get more long-term resources and influence), in order to “purchase” the avoidance of unethical behavior in the near-term—just like how the guy in §4.2 spent his (non-metaphorical) money on fancy parties. Other things equal, the ruthless AIs will wind up dominant, since they have a broader action space to optimize over, and never have to make tradeoffs.

Now that’s a real argument, but far from decisive. Or at least, it’s not obvious whether it’s decisive or not. For one thing, maybe there will be a superintelligent AI Singleton, and then it won’t have competition. For another thing, Thing B is an “other things equal” argument, but other things are not equal! Some AIs may start with vastly more resources and intelligence than others. There’s a whole contentious debate about how this would play out, which is outside the scope of this post.[[3]](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnthljtuj50ra)

# 6. Two other “coherence arguments” that share the same trenchcoat issue

In addition to the example in §1, I’m familiar with two other examples of “coherence arguments” that share this same issue: they are two things in a trenchcoat, one of which is a strong argument related to “not making mistakes by your own lights”, and the other a weak argument related to “pure long-term consequentialism” (caring about eventual outcomes to the exclusion of everything else).

Here’s a summary:

***Coherence Argument #2 (“Internal Competition Argument”):****As an AI self-reflects, learns more, and self-modifies, it “becomes more coherent”*.

* Parallel to Thing A, this argument *strongly* implies that a future powerful AI will not forgo predictable opportunities to do better by its own lights, and it won’t start long-term projects but then tear them down unfinished because it got into a foul mood, etc.
* Parallel to Thing B, this argument *maybe, dubiously, contingently* implies that a future powerful AI will care about future outcomes to the exclusion of everything else. For example, if an AI has both a desire to create a good long-term future, and also a desire to be a good friend, will the former squash the latter, as the AI self-reflects and self-modifies? Maybe, but I’m kinda skeptical. I think it’s an open question. See my post [“Foom & Doom” §2.8.2](https://www.lesswrong.com/posts/bnnKGSCHJghAvqPjS/foom-and-doom-2-technical-alignment-is-hard#2_8_2_I_m_more_bullish_on__impure_consequentialism_).

***Coherence Argument #3 (“Training Argument”):****As an AI gets trained, e.g. by RLVR, it “becomes more coherent”*.

* Parallel to Thing A, this argument *strongly* implies the same things as above: powerful AIs won’t do things that they will predictably regret, etc.
* Parallel to Thing B, this argument *contingently* implies that powerful AIs will care about long-term future outcomes to the exclusion of everything else. It’s “contingent” because it depends on what training algorithm will be used by future AI developers. If future AI developers use more and more long-horizon RLVR forever, then yeah, the argument goes through. Whereas if they find a much better training approach, then the argument doesn’t go through—and there are strong reasons to believe that a much better training approach exists, even if we haven’t invented it yet.[[4]](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnae6dze5fpd7) Again see [“Foom & Doom” §2.8.2](https://www.lesswrong.com/posts/bnnKGSCHJghAvqPjS/foom-and-doom-2-technical-alignment-is-hard#2_8_2_I_m_more_bullish_on__impure_consequentialism_), along with my follow-up posts [“Why we should expect ruthless sociopath ASI”](https://www.lesswrong.com/posts/ZJZZEuPFKeEdkrRyf/why-we-should-expect-ruthless-sociopath-asi), and [“RL & search is a terrifying way to build AGI (an FAQ)”](https://www.lesswrong.com/posts/KHyBocZncAmtu4Jbc/rl-and-search-is-a-terrifying-way-to-build-agi-an-faq).

# 7. Conclusion

We should remove the trenchcoat. “Coherence arguments”, of the sort in §1 and §6, have a long and respected history, and are technically sound, but they are pedagogically harmful when we talk about them in a way that lumps Thing A and Thing B together, by inviting accidental conflation of a strong effect with a weak effect. Instead, we should talk about the two things separately, and call them by different names.

(And I propose that the Thing B aspects of §1 and §6 should be called “The External Competition Argument For Pure Long-Term Consequentialism”, “The Internal Competition Argument For Pure Long-Term Consequentialism”, and “The Training Argument For Pure Long-Term Consequentialism”. Very catchy, right?)

Back to AI, once we free ourselves from this potential conflation, we’ll correctly recognize that the (so-called) “coherence arguments” for future AI being a ruthless long-term consequentialist (with instrumental convergence and incorrigibility etc.), are weaker and more contingent than, say, the very strong “coherence argument” that the stock market won’t have obvious exploitable arbitrage opportunities, or the very strong “coherence argument” that a smart self-modifying AI won’t predictably change its deepest desires on account of a mood swing.

To be clear, [I still expect future AI to be a ruthless long-term consequentialist that kills us all!](https://www.lesswrong.com/posts/ZJZZEuPFKeEdkrRyf/why-we-should-expect-ruthless-sociopath-asi) I’m not saying it’s an easy problem, just that there’s hope. Let’s get to work! See links in §5.2 & §6.

*Thanks Habryka for spending a long time arguing with me (see §3). Thanks Seth Herd for critical comments on a draft.*

1. **[^](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnref62p2u4nui4h)**

   By this point I’m pretty burned out on debating the proposition “coherence arguments do not entail goal-directed behavior”, and again I concede the point under dispute, but just to explain what the relationship is: If you take off the trenchcoat and pull the two things apart into two totally different topics, you’ll find that one of them is *definitely* “a coherence argument”, and the other one *definitely* “entails goal-directed behavior” (in a nontrivial way that doesn’t assume any kind of goal-direction whatsoever at the outset). But you don’t really get both halves of the sentence simultaneously. (Or at least, not centrally; it depends a bit on terminology and context.)
2. **[^](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnrefptj2aghz94)**

   More generally, I’d vote for *never* using words like “incoherent”, “Dutch-book-able”, “exploitable”, etc. in a context where we’re just talking about Thing B by itself. If someone (e.g. the “asshole restaurant customer” above) winds up with a smaller fraction of the wealth because they traded away some wealth for something else that they wanted more, and if they knew what they were doing and were happy with the results … then that’s just not how a term like “getting exploited” would normally be used and understood. Just my opinion, I’m not the Terminology Police.
3. **[^](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnrefthljtuj50ra)**

   In my mind, this debate was mostly kicked off by [“The strategy-stealing assumption” (Christiano 2019)](https://www.lesswrong.com/posts/nRAMpjnb6Z4Qv3imF/the-strategy-stealing-assumption), which then spawned a bunch of follow-up discussion and debate over the years, including [my own 2022 contribution](https://www.lesswrong.com/posts/LFNXiQuGrar3duBzJ/what-does-it-take-to-defend-the-world-against-out-of-control) on the pessimistic side. For the record, [I expect an ASI Singleton](https://www.lesswrong.com/posts/yew6zFWAKG4AGs3Wk/foom-and-doom-1-brain-in-a-box-in-a-basement#1_8_7_Decisive_Strategic_Advantage__DSA__seems_hard_to_avoid), for better or worse, which would make that whole debate moot.
4. **[^](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#fnrefae6dze5fpd7)**

   As a (probable) existence proof, [I claim](https://www.lesswrong.com/posts/qNZSBqLEh4qLRqgWW/intro-to-brain-like-agi-safety-6-big-picture-of-motivation#6_4_1_In_what_sense_is_this__model_based_RL__) that *human brain within-lifetime learning* is some kind of model-based reinforcement learning algorithm, and it leads to us having the capability to build the whole global economy from scratch, but it also leads to us simultaneously [caring a lot about norm-enforcement and self-image and so on](https://www.lesswrong.com/posts/d4HNRdw6z7Xqbnu5E/6-reasons-why-alignment-is-hard-discourse-seems-alien-to).

  
  
[Discuss](https://www.alignmentforum.org/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a#comments)
