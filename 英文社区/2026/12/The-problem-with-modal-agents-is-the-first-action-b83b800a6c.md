---
title: "The problem with modal agents is the first action"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-02T13:35:22+08:00"
link: "https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action"
tags: ["模态智能体", "决策理论", "证明搜索"]
---

# The problem with modal agents is the first action

作者分析MIRI模态对抗赛负面结果的成因，认为问题出在模态智能体在不一致假设下的首个动作。

[阅读原文](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action)

## 内容

MIRI's "[modal combat](https://www.lesswrong.com/posts/iQWk5jYeDg5ACCmpx/robust-cooperation-in-the-prisoner-s-dilemma?commentId=KJSvrH95pou2tZpae)" tournament was fun, but [the paper](https://arxiv.org/abs/1401.5577) had disappointing negative results.
Nobody seems too hopeful about the future of decision theory based on proof search.

Except for me, because I think the problem is not proof search, it's the specific form of the "modal agents" in the tournament.
I've been working on an alternative, and posted [some disappointing early results](https://www.lesswrong.com/posts/mLsxPqcqreDqwNDg9/from-modal-agents-to-simultaneous-proof-search-a-first), though I'll be posting some progress soon.

I met [orthonormal](https://www.lesswrong.com/users/orthonormal) today and told him I loved the modal combat paper and had learned provability logic.
He told me that he had bad news, and showed me an example where nothing like a modal agent can succeed.

I actually found this encouraging rather than disappointing.
The cause of the problem seems to be the way modal agents behave under the assumption of inconsistency.
That's precisely what I've been trying to fix.
Now at least I have a demonstration in hand that it's a problem.

## Modal agents

The tournament included a CooperateBot which always cooperates, and a DefectBot which always defects, and various modal agents.
A modal agent takes an opponent as an argument, and decides whether to cooperate () or defect () based on a proof search of this form:

```
def X(Y):
  for proof in PA:
    if proof proves {I should cooperate}:
      return C
  return D
```

For FairBot, "I should cooperate" is "my opponent cooperates with me", that is, .
For PrudentBot it's "my opponent cooperates with me, and if PA is consistent, my opponent defects on DefectBot".

Using this implementation would require terminating the loop at sufficiently long proofs, or we would never get to the defection branch.
For the tournament, there was no such cutoff.
Instead, matches were decided using provability logic.
Effectively, we bypass the loop if we can prove it never terminates.

That seems weird, but let's not worry about it.
I want to focus on another property, one that may seem innocent at first:
If PA is inconsistent, a modal agent cooperates.

[Modal agents were generalized to a decision theory called modal UDT](https://www.alignmentforum.org/posts/5bd75cc58225bf0670374ed6/an-implementation-of-modal-udt).
Modal UDT uses a chain of these loops: "if there's a proof, do this, otherwise..."
If PA is inconsistent, we always take the first action in the chain.

I need a name for the action you take if PA is inconsistent.
Not "default action", since we use that term for a FairBot's defection, or more generally what modal UDT does when it doesn't find any of the proofs it's looking for.
How about "first action".

## What's wrong with first actions

[orthonormal](https://www.lesswrong.com/users/orthonormal) showed me a simple cooperation problem that can't be solved by any bot with a first action.
He says it came out of conversations with [Andrew Critch](https://www.lesswrong.com/users/andrew_critch) and Claude.

Our goal is to design a bot that does as well as possible against two other bots, and .
These other bots have three possible actions, which we'll call 1, 2, and 3.
Our bot only has two actions: 1 and 2.
The game is to match the actions of the other bots.

if it can prove that , 3 otherwise.

if it can prove that , 3 otherwise.

This seemed easy to me.
We just need a bot such that and .
Right?

But for a bot with a first action, whether it's 1 or 2, these cannot both be provable.
We can see that with this theorem of provability logic:

I'm writing the premises above the line, the conclusion below.
What I mean is that GL derives a material conditional, with the conjunction of the premises as the andecedent, and the conclusion as the consequent.

Interpret as , and as .
, then, is the condition for .
means , so is the condition for .

The first premise says that either 1 or 2 is the first action.
More precisely, that there is some first action characteristic to the bot, which is the same in both matches.

The conclusion is that or is going to return 3.

## Is it a fair game?

Something that has bothered me about modal combat: should it really count against me if I can't achieve mutual cooperation with FairBot?

FairBot searches for proofs in PA.
What if I do achieve mutual cooperation with a FairBot searching for proofs in PA+1?
When I play defect-defect with the PA FairBot, I don't [regret my rationality](https://www.lesswrong.com/posts/6ddcsdA2c2XpNpE5x/newcomb-s-problem-and-regret-of-rationality), I regret FairBot's limitations.

Maybe you can say the same here.
I tried adapting the previous theorem for searches in PA+1.
This is what it would look like, but it's *not* a theorem:

But then how do FairBots cooperate with each other with their weak proof systems?
They don't need consistency assumptions, because the first action of the other FairBot is cooperation.
So if they can prove under consistency that the opponent cooperates back, then they can also prove it from inconsistency.

So can we do without first actions?
More on that later.

  
  
[Discuss](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action#comments)
