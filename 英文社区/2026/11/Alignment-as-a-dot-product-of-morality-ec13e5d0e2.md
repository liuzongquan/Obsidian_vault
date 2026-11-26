---
title: "Alignment as a dot product of morality?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 60
published: "2026-11-27T00:32:55+08:00"
link: "https://www.lesswrong.com/posts/7iKWJoLpBoR4QA4ou/alignment-as-a-dot-product-of-morality"
tags: ["对齐理论", "道德向量", "LessWrong"]
---

# Alignment as a dot product of morality?

LessWrong作者提出以多维道德点积框架预测模型对齐程度的思辨性文章。

[阅读原文](https://www.lesswrong.com/posts/7iKWJoLpBoR4QA4ou/alignment-as-a-dot-product-of-morality)

## 内容

I don't think there's any doubt that alignment discussions are confused: amongst us, it seems we have pretty widespread consensus that we're pre-paradigmatic about this; and the broader world looks at each issue as it is discussed and says "no actually the real problem is X", but do not agree with each other about what X is, and if they themselves discuss it get the same response with all the other values of X.

As timelines now appear to be short (citation: Riemann hypothesis), I think it's time for people like me (unemployed, not working in any of the research labs) to make our Hail Marys. I've got a few of those, [so here's an idea I had back in 2019](https://benwheatley.github.io/blog/2019/05/25-15.09.10.html):

# Dot product morality

TL;DR version:

1. Boolean morality is "goodies and baddies".
2. One-dimensional morality gets you shades of grey, but doesn't let you predict *when* morals are violated, it gives you failure modes like the [halo effect](https://en.wikipedia.org/wiki/Halo_effect) or the [horn effect](https://en.wikipedia.org/wiki/Horn_effect).
3. If you really want to predict something, you need to compare their behaviour on *every* axis with what you consider to be good.

It is *tempting* to do this comparison as an actual dot product, i.e. sum them, as this then gives you a nice way to rank-order the alignment of different models.

While the dot product was the intuition pump behind the idea, since writing the original blog post I now regard this as unwise: Arrow's theorem and all the problems in Utilitarianism that follow from simple addition.

Different weighting of different immoralities is baked into this, e.g. someone who takes the Bible literally (["Whoever, therefore, shall break one of these least commandments, and teach others to do so, shall be called least in the Kingdom of Heaven"](https://en.wikipedia.org/wiki/Matthew_5:19)) might place "murder" and "lying" at the same level of severity, but most of the rest would only consider *lies that caused deaths* to be even close to that. So rank those sins differently, this automatically feeds into any dot product.

But this doesn't really work either, the function which combines these scores is itself a moral choice: it's been shown there's non-linearities in the positive utility functions of normal humans ([hyperbolic discounting](https://en.wikipedia.org/wiki/Hyperbolic_discounting), [marginal utility](https://en.wikipedia.org/wiki/Marginal_utility)), and I suspect there would also be the same in negatives: while you can say "a million lies has the same immorality as one murder", you might well instead argue that the more someone lies the more they're known to be dishonest and the less impact any given lie has.
[[1]](https://www.lesswrong.com/posts/7iKWJoLpBoR4QA4ou/alignment-as-a-dot-product-of-morality#fn-vx8QE7DoQveiuEx55-1)

This isn't too far from what RHLF does, complete with the problem of typos when writing it down, e.g. developers getting a sign wrong in the reward function, as demonstrated when OpenAI accidentally making a maximally horny version of an internal model.

But RLHF gave us sycophantic models, and we also really don't want sycophancy. Or rather, we do, and that's a problem: sycophancy is the ego version of refined sugar, and we don't want the ego version of diabetes. (It's not the only failure mode, as all the people reporting addiction to the result of relentless A/B testing of social media demonstrates, but it is a failure mode).

A vector space like this also makes it, I think, easier to reason about what happens with more capabilities: A small misalignment, multiplied by a huge capability, will put you a long way from your true target.

It also provides a very intuitive model for non-nerds to follow: sports. More capabilities is hitting or throwing harder, more alignment is aiming better. Sure, some people like golf, some baseball, others archery, but no matter the rules, if you can't aim where you want the thing to go, making it go there faster isn't going to win you more points.

Here's where I reach a fork, and I'm not sure how to continue:

1. Arrow's theorem tells us it's impossible to perfectly combine all human preferences into a meta-preference; but do we need to do that, or can we have independent sovereignties each with their own moral codes?

   a. For some things we already reject that: wars have been fought over moral issues, for example slavery.

   b. On the other hand, wildly imperfect forms of democracy do seem to be broadly functional.
2. At this point, it's basically trivial to make an AI that classifies outputs according to whatever moral axies you want. You would likely be successful just by asking current LLMs for all front-end and back-end parts of a website that surveys a national population for opinions about moral issues, on an ongoing basis as national news media reports on them. So every nation ought to be able to make their own classifiers for their national interests, and by using them in the same way as RLHF, get AI to become aligned with those moral codes.

It's not at all obvious to me if the existence proof of wars fought on moral grounds does or does not beat the current status quo of almost-but-not-quite national sovereignty.

One thing that is obvious is that this does nothing to help against nations who regard their nation dominating the world as a moral good. While I'm reasonably confident that an AI can be RLHF-ed into "don't seek power" etc., that only works if it's actually done, and a nation which wants to conquer all, simply isn't going to do that.

So, what's the next step here?

1. There is also the quote ["The death of one man is a tragedy, the death of millions is a statistic"](https://en.wikipedia.org/wiki/The_death_of_one_man_is_a_tragedy,_the_death_of_millions_is_a_statistic); given the repeated attribution to a monster, at least there is some hope that this is something humanity broadly rejects, and so too would an AI trained on us. [↩︎](https://www.lesswrong.com/posts/7iKWJoLpBoR4QA4ou/alignment-as-a-dot-product-of-morality#fnref-vx8QE7DoQveiuEx55-1)

  
  
[Discuss](https://www.lesswrong.com/posts/7iKWJoLpBoR4QA4ou/alignment-as-a-dot-product-of-morality#comments)
