---
title: "Counting Arguments for AI Doom - Distilling the Discussion"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 60
published: "2026-12-03T15:35:28+08:00"
link: "https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion"
tags: ["AI末日", "schemer", "计数论证"]
---

# Counting Arguments for AI Doom - Distilling the Discussion

文章梳理关于AI末日计数论证的讨论，围绕SGD是否更可能选出伪装对齐的schemer模型。

[阅读原文](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion)

## 内容

*This post was produced as a part of Helena Tran's SPAR stream "Curating AI Safety Comment Threads." Not aiming to be comprehensive, just to distill what I think are the most important aspects of the discussion. I wrote it with substantial help from Claude; details at the end.*

## Introduction

A "schemer" is an AI that has some misaligned long-range goals, but pretends to be aligned to the goals of the training process for instrumental reasons—e.g. to survive, gain power, and/or protect its own goal from being modified.

A common argument for why we should expect AI doom, in particular doom caused by scheming AIs, is that there are lots of different goals you could have that would motivate you to pretend to be aligned to the goals of the training process, and relatively few goals that would lead you to *actually* be aligned to the training process. Nora Belrose and Quintin Pope [call this](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom) the *Counting Argument* (for AI Doom).
[[1]](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fn-8a3yasSiNkHp8CRF5-1)
 More formally, we can say something like this:

1. "Stochastic Gradient Descent" ("SGD," the process that all modern AI models are trained with) will select models that get high reward.
2. Models must have fairly specific goals in order to get high reward without scheming.
3. By contrast, models that scheme are free to have almost any (long-term) goals.
4. In this sense, among models that get high reward, there are "more" schemers than non-schemers.
5. We don't have strong reason to think that SGD actively favors non-schemers.
6. If there are "more" schemers than non-schemers, and we have no strong reason to think SGD favors non-schemers, then, we should expect SGD to select a schemer.
7. Therefore, we should expect SGD to select a schemer.

Pope and Belrose, in their original post, argue that this counting argument is fatally flawed. If this is right, it undercuts, to my mind, one of the central arguments for AI risk.

There is a lot of useful discussion buried in the comment section of [that post](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom), so I thought it would be worthwhile to try to distill that discussion.

## The Overfitting Parody

Pope and Belrose argue that we can construct a structurally identical argument for a conclusion we know to be false: that large neural networks should overfit to their training data and fail to generalize—a *Counting Argument for Overfitting*. It goes like this:

1. SGD will select models that score highly on the training set.
2. Neural networks must implement fairly specific functions in order to generalize beyond their training data.
3. By contrast, networks that overfit to the training set are free to do almost anything on unseen data points.
4. In this sense, there are "more" models that overfit than models that generalize.
5. We don't have strong reason to think that SGD actively favors models that generalize.
6. If there are "more" models that overfit than models that generalize, and we don't have strong reason to think that SGD actively favors models that generalize, then we should expect SGD to select a model that overfits.
7. Therefore, we should expect SGD to select a model that overfits.

**The problem is that (for reasons they explain in their post) we *now* know that neural networks *don't* overfit.** But for a long time, it was true that we didn't have strong evidence that SGD actively favored models that generalize. So there must be something wrong with the structure of this argument.

Pope and Belrose's diagnosis is that these arguments both share a common move, namely premise 6, which is derived from the more general **Principle of Indifference**:

> **Principle of Indifference**: In the absence of a reason to think certain outcomes are favored over others, one should assign equal probability to every possible outcome of a random process.

If we think of a simple case like a 6-sided die, this principle seems to explain it: there are 6 possible outcomes, so we should assign each a probability of 1/6.

The problem is that the Principle of Indifference is highly sensitive to how exactly you define the space of possible outcomes. For example, if we think of the space of possible outcomes for a 6-sided die as every possible *angle* at which the die could land, instead of every *face* that could land facing up, now the indifference principle fails miserably: the die is much more likely to land flat than it is to land, say, balanced on one of its corners (unless you are watching [Critical Role](https://www.youtube.com/c/criticalrole), where their dice seem to land cocked multiple times per session). And of course, there's the classic: I may as well buy a lottery ticket, because *either I'll win or I won't*, right?

So, Belrose and Pope's argument is this: the Counting Argument for Overfitting sucks because it relies on the Principle of Indifference, which depends strongly on how you carve up the space of possible outcomes. Since the two arguments are structurally identical, **they conclude that the Counting Argument for AI Doom fails also.**

Commenters mostly raised two possible ways of rescuing the Counting Argument for AI Doom:

1. Ex ante, it *made sense* to expect neural nets to overfit, so the Counting Argument for Overfitting isn't so bad after all.
2. If we carve the possibility space correctly, the Counting Argument for Overfitting correctly breaks down while leaving room for the Counting Argument for AI Doom to succeed.

I'll discuss each of these in turn.

## The Ignorance Prior

The first strategy (based on [this comment](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=Q3RoZ8xSDb5adokCo) from Joe Carlsmith and [this comment](https://www.lesswrong.com/posts/yQSmcfN4kA7rATHGK/many-arguments-for-ai-x-risk-are-wrong?commentId=XGCmTphPyZeezAN8X) from Vanessa Kosoy) is to argue that the counting argument simply sets a *prior* for when we don't have much information to go on in a domain. And a prior can be a perfectly reasonable starting point even if it later turns out to be wrong.

Carlsmith offers an analogy: "Suppose that all we know is that Bob lives in city X, that he went to a restaurant on Saturday, and that town X has a thousand chinese restaurants, a hundred mexican restaurants, and one indian restaurant. What should our probability be that he went to a chinese restaurant?"

It seems like in the absence of further evidence, we should place a pretty high credence that Bob chose a Chinese restaurant. There are all sorts of reasons Bob might actually have chosen a Mexican or an Indian restaurant instead—maybe he likes Mexican food more, or maybe an Indian restaurant is a block from his apartment. But *without further evidence*, Chinese seems pretty likely. This is true even if we know that, in another similar scenario, Bob chose a less-numerous option. The Counting Argument here is just a way of setting a *baseline*, which we update with further evidence; even if it doesn't end up matching Bob's actual restaurant choice, it could be a reasonable assumption *ex ante*.

Similarly, even though we *now* know that SGD favors models that generalize, we didn't know that *then*, and it was reasonable to assume, based on the counting argument, that it wouldn't. And without further evidence about SGD's biases related to scheming models, it's reasonable to take the prior provided by the Counting Argument.

Interpreted this way, the counting argument is no longer a claim about what SGD actually tends to do, but about what *we* should believe when we *don't know* what SGD tends to do. However, this doesn't solve the problem that indifference reasoning leads to inconsistent probability assignments when applied naively ("the lottery is 50-50"). You need *some* way of privileging a particular carving of the possibility space. But if we *don't know* what the right way of carving the space is, that doesn't mean we should infer that we *won't* get schemers, or that neural networks *will* generalize well, etc.

It seems like part of the debate is about how to assign probabilities when we *don't know* what the right way to carve the space is. One side says "use the counting argument." The other side says, "but the counting argument assumes you already know how to carve the space." And the first side replies "but how else would you assign probabilities when you're highly unsure?" Still, as Kosoy points out, just because it's hard to formulate the argument for doom precisely doesn't mean we should assume we are safe.

## What are we being indifferent over?

Another strand of comments tackles this problem head-on, and tries to settle how we *should* carve possibility space in this context.

Belrose and Pope interpret the counting argument as applying the principle of indifference to *functions*: the different input-output behaviors a network could end up with.
[[2]](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fn-8a3yasSiNkHp8CRF5-2)
 For overfitting, that looks something like this:

> Of the *functions* a neural network could implement that give correct answers on the training data, most give wrong answers on unseen data. So we should expect SGD to select a model that doesn't generalize to unseen data (i.e. to overfit).

And for the Doom argument, that looks like this:

> Of the *functions* a neural network could implement that behave well during training, most behave badly once deployed. So we should expect training to select a model that behaves badly once deployed (i.e. a schemer).

This applies the indifference principle over functions, meaning we treat all *functions* as being equally likely. But even the proponents of the counting argument in the comments (Evan Hubinger and Ryan Greenblatt) agree that *this* version of the counting argument fails. [Hubinger](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=2hGcdoMiFBkZnYAB7) agrees that counting over functions "predict[s] overfitting rather than generalization." But the two sides disagree over what this *shows*. Belrose and Pope think it shows that counting arguments are bad in general. Their critics (Hubinger and Greenblatt) think it shows that the space of possible functions is the wrong space to run a counting argument over.
[[3]](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fn-8a3yasSiNkHp8CRF5-3)
 [Ryan Greenblatt](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=uAGa3oLkChK6auBnL) [calls](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=ddtDzCwN23dP7eKST) counting over functions "cursed", for a couple of reasons. (He doesn't spell these out. What follows is my best attempt at a reconstruction, after talking it through with Claude.)

First, take the space of *all possible* functions, some of which may assign a real number output to each of infinitely many inputs. There is no way to have a uniform probability distribution over all such functions. This is for the same reason you can't have a uniform probability distribution over all of the real numbers.
[[4]](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fn-8a3yasSiNkHp8CRF5-4)

Now suppose instead we restrict ourselves to just the functions the network can actually represent. For these, you *can* construct a uniform distribution over them.
[[5]](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fn-8a3yasSiNkHp8CRF5-5)
 But this will predict overfitting. A function is just a list of input-output pairs, so if every function is equally likely, then knowing what a function does on just the training inputs doesn't tell you anything about what it will do on *other* inputs, without more information. **So since there are *more* (representable-by-the-network) functions that overfit than ones that don't, the counting argument predicts that the network will overfit.** Real networks do much better than this, so this can't be the right way to weight the possibilities.

So treating all functions as equally likely won't work. Instead, take some *other* space whose elements map onto functions, many-to-one, and treat the elements of *that* space as equally likely. Functions that many elements map onto then get more weight. Two such spaces come up in the thread: programs, and parameter settings.

Hubinger runs a version of the argument over the space of programs. Many different programs compute the same function, since you can always pad a program with extra code that never runs. And simpler functions can be implemented with shorter programs. But that actually means that there's more room at the end of the program for junk code that doesn't matter (if we're counting over programs that are all the same length). So a simple function, like "fit a line to the data," can actually have more programs that implement it than all of the different ways of memorizing the data put together—as long as we count all the different *ways* it can be implemented (junk code included).
[[6]](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fn-8a3yasSiNkHp8CRF5-6)
 So when counting (fixed-length) programs, the parody argument fails, and counting actually predicts generalization, not overfitting. Hubinger [argues](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=RtMbgqXnrasA3xiNu) that the same reasoning favors schemers, on the assumption that "has *some* long-term goal" is shorter to represent in code than "has the aligned goal in particular."

But: all sides basically agree that this setting doesn't tell us that much about neural networks in particular. Belrose [thinks](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=qYHhWkMwwWKYBtdFF) it "has zero relevance to deep learning," Turner [calls](https://www.lesswrong.com/posts/yQSmcfN4kA7rATHGK/many-arguments-for-ai-x-risk-are-wrong#Recovering_the_counting_argument_) it "totally irrelevant," and Hubinger says it isn't his reason for expecting scheming anyway: he used it to show that the parody's logic is unsound, and "if I weren't responding to this post specifically, I probably wouldn't have brought up [counting over programs] at all."

So what would be more relevant? The space of *parameter settings*: the actual numbers inside the network. **Both sides accept that this space would be a good one to run a counting argument in.** But even proponents agree that we don't currently have a deep enough understanding of parameter-space to make it rigorous. Hubinger [writes](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=2hGcdoMiFBkZnYAB7): "I'm very happy with running counting arguments over the actual neural network parameter space; the problem there is just that I don't think we understand it well enough to do so effectively." Greenblatt [writes](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=4tHDqeNHdJEzAts5y): "I don't think there are 'solid' counting arguments."

We *can* say that the overfitting half comes out right. Like with programs, many different parameter settings map to the same behavior, the same input-output function, and [empirically](https://arxiv.org/abs/1805.08522), far more parameter settings map to functions that generalize. Nobody fully understands why, but it is well-supported. **So counting parameter settings correctly predicts that networks generalize.**

But on the scheming half, all we have is each side's guess about how the count would come out. Hubinger [thinks](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=2eWt2qQTHAfDjFqFd) neural networks favor simple functions in much the way that counting programs does, so he expects the lesson from programs to carry over: schemers come out ahead. But Belrose [points to](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=qYHhWkMwwWKYBtdFF) the distribution over functions you get by setting a network's parameters at random (roughly, the "neural network Gaussian process (NNGP)"), and says that what we know about it suggests the opposite. This distribution is "biased toward lower frequency functions," meaning (as the [original post](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom) puts it) "functions whose outputs change little as their inputs change." A schemer is the opposite kind of function: it has to "change its behavior dramatically" in response to "subtle cues" that it is no longer being tested. So she thinks this "cuts against scheming."

Interestingly, Hubinger [agrees](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=cFBLRbvRb9S5CtxMY) that counting arguments based on the NNGP are "exactly the sort of counting argument that I like!" though he warns that "it gets quite tricky to connect those sorts of low-level properties to high-level properties about stuff like deception." Belrose's [reply](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=okiamypmmmtfeCmXK) is that nobody has actually made one: "Then make an NNGP counting argument! I have not seen such an argument anywhere."

So although the dispute doesn't get resolved, it does seem like a crux has been found: when you count parameter settings, do schemers come out ahead? I don't think anyone knows the answer here yet.

## Conclusion

So, to summarize: The Counting Argument for AI Doom says that there are, in some sense, "more" AIs that have misaligned goals than aligned ones, and therefore we should expect SGD to select an AI with misaligned motivations. But Belrose and Pope argue that this is wrong. There is a parallel counting argument for expecting SGD to produce networks that overfit their training data. But we know there must be something wrong with this argument, because its conclusion is false. The problem with it is that it relies on the Principle of Indifference, which depends strongly on how you carve up the space of possible outcomes. And since the Counting Argument for AI Doom also relies on the Principle of Indifference, it doesn't work either.

There are a couple of ways the Doom argument can be defended. First, maybe the Overfitting argument isn't so bad: maybe it was reasonable to expect, in advance, that neural networks would overfit, and so it's not unreasonable to expect, in advance, that SGD will select a misaligned AI. And second, maybe if we're careful about how to specify the argument, counting predicts both generalization and scheming. If we count over functions, that predicts overfitting—but maybe that means we should count over something else, instead. If we count over parameter settings, this does predict generalization. The question is whether it also predicts scheming. And both sides agree that we'd need to do more work to have a rigorous answer, here. So this seems to be a [double crux](https://www.lesswrong.com/w/double-crux).

Before digging into the comments, the post's refutation of the counting argument seemed pretty decisive to me. And the counting argument does seem like a central move in a lot of cases for AI risk. But after digesting the back-and-forth in the comments, I think the issue is not yet settled: if people like Hubinger, Turner, and Belrose don't think we know enough about parameter space to settle whether schemers or non-schemers are more common in it, then I don't think I know either. For what it's worth I'd lean towards Hubinger's view here, but ultimately I think more empirical work is needed to settle the issue.

Does this mean that the case for risk in general is as uncertain as the counting argument? I do think the general case for risk is disjunctive enough that, even though the counting argument is less certain than I thought, the case for risk itself is still quite solid. Mainly: the counting argument is an argument that *inner* alignment is hard. So even if it fails, and even if that's enough to conclude that inner alignment is easy, *outer* alignment still seems quite hard. And of course, we now have empirical evidence that inner alignment is *not* easy (from things like the Hugging Face incident). And the point that we only get one critical try still makes alignment hard, even if it turns out to be in some objective sense on the easier end of the distribution of engineering challenges. And on top of this, even if inner alignment is easy, and even if it generalizes beyond the training distribution, the regime where the AI is a superintelligence and thus vastly more capable than humanity is so out-of-distribution that alignment may still not generalize to it.

*Claude estimates it contributed about 15% of words and 25% of ideas, almost all in the "What are we being indifferent over?" section and two footnotes; it also pulled the full comment threads, found and checked every quote and link against the source, and explained the measure theory behind the "cursed" argument, while I chose the threads, decided what the debate was about, wrote the rest of the post, and rewrote its drafts in my own voice.*

1. There have been a number of versions of this argument given over the years. Belrose and Pope are most directly responding to Carlsmith's version in *Scheming AIs*, but Evan Hubinger and MIRI have also given versions of this argument. The formulation I'm giving is distilled from several, but closest to a mix of Carlsmith's strict version (quoted by Belrose and Pope) and the one he gives in [his reply](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=Q3RoZ8xSDb5adokCo). [↩︎](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fnref-8a3yasSiNkHp8CRF5-1)
2. As [Hubinger](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=2hGcdoMiFBkZnYAB7) and [Alex Turner](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=tC6EjLHpC5RquvG2w) point out in the comments. [↩︎](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fnref-8a3yasSiNkHp8CRF5-2)
3. They also argue that no one serious ever meant to run a counting argument over functions, but I won't try to adjudicate that dispute here. [↩︎](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fnref-8a3yasSiNkHp8CRF5-3)
4. Basically: in uncountable domains, a "uniform distribution" means cutting the domain into equal-sized chunks, and assigning equal probability mass to each of these chunks. (So, for the reals: the interval [0,1), the interval [1, 2), the interval [2, 3), ... etc.) But if you cut the real line into equal-sized chunks, you'll get infinitely many chunks. And then you have two choices: you can assign 0 probability to each chunk, or non-zero probability. If you assign 0 probability to each chunk, the total probability you assign will be 0; if you assign non-zero probability, then the total probability you assign will be infinite. But the total probability you assign has to add up to exactly 1. So there's no uniform distribution over the reals; a similar argument shows there is no uniform probability distribution over functions (if the functions can assign a real number to each of infinitely many inputs). [↩︎](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fnref-8a3yasSiNkHp8CRF5-4)
5. This is basically because any real neural network runs on a digital computer, so it has finitely many possible inputs and outputs, and therefore finitely many possible functions from inputs to outputs. And any finite set has a uniform distribution: just give each member the same probability. [↩︎](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fnref-8a3yasSiNkHp8CRF5-5)
6. Hubinger's argument is actually a bit more in-the-weeds than this. (See [this comment](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=7H7qsxH9vgFnJMq3Q) by Ryan Greenblatt for a nice summary that Hubinger [endorses](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom?commentId=vJ5TETifRXTfG9Ain).) He considers programs as represented by strings of bits. So, let's imagine the program that fits a line to the datapoints is something like 01001. There are lots of programs that memorize the dataset, but all of them look like (say) 010000100111110011100011001100\*\*\*\*\*\*\*, where the first 30 bits that they have in common specify what they do on all the training datapoints, and the remaining bits specify what they do on other datapoints (which is where they differ). Their shared prefix is longer than the line-fitting program, because they have to specify all the datapoints individually. So it looks like there are *more* programs that memorize the data (because there's just one line-program, but there are 2^7 memorizer programs because they all differ in the last 7 bits). But this assumes each program ends after the part that implements its algorithm. So Hubinger says we should count *infinite* bitstrings instead. Every infinite string that starts with 01001 counts as an implementation of the line, because the computer stops reading once it has read a complete program. Now all the strings are the same length, so the same argument I made in the main text works: strings starting with 01001 have a larger share of all possible strings (1 in 32) than all of the memorizers put together (1 in 2^30, aka about 1 in a billion, since my example "memorizer" prefix was 30 bits long). [↩︎](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#fnref-8a3yasSiNkHp8CRF5-6)

  
  
[Discuss](https://www.lesswrong.com/posts/8mXBp87CEy8BjnqqZ/counting-arguments-for-ai-doom-distilling-the-discussion#comments)
