---
title: "Mechanizing metamathematics with modal logic"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 65
published: "2026-12-04T14:51:32+08:00"
link: "https://www.lesswrong.com/posts/TGJZ3qkGnke3kTyBq/mechanizing-metamathematics-with-modal-logic"
tags: ["模态逻辑", "哥德尔不完备", "可证性谓词"]
---

# Mechanizing metamathematics with modal logic

LessWrong文章用模态逻辑的形式化规则机械化处理哥德尔不完备定理证明中较机械的部分。

[阅读原文](https://www.lesswrong.com/posts/TGJZ3qkGnke3kTyBq/mechanizing-metamathematics-with-modal-logic)

## 内容

I think you can divide the proof of Gödel's incompleteness theorems into the interesting part and the boring part.

The interesting part is the construction of the Gödel sentence in Peano arithmetic.
I mean conceptually interesting, because as tedious as the construction gets, it expresses Gödel's great insights: that number theory can express its own rules, and that sentences can implicitly refer to themselves.

From there, the incompleteness theorems themselves are a logical exercise.
I think logical exercises are fun, but I call this the boring part anyway because there's nothing new conceptually.

With modal logic, you can make the conceptually boring part completely mechanical.
There's a decision procedure for whether a sentence is a theorem, and doing it on paper feels as mindless as long division.
Don't imagine step-by-step proof, which has an element of creativity.
It's in the same spirit as making a truth table: algorithmic, and based on the semantics of the logic.
For a more concrete image, you can see [my previous post on tableaux](https://www.lesswrong.com/posts/7jEAhhDJYpiufih9G/how-to-read-tableaux-a-formal-system-for-modal-logic-with#Where_I_m_going_with_this).

I can't teach you how to do modal logic in a post, but I want to show you what modal logic can do.
I'll show you which metamathematical arguments can be formalized in modal logic, and thus mechanized.

## The modal logic for a provability predicate

We'll write the provability predicate of as a box: means .

Modal logic provides the rules for the behavior of this box.

Or rather, there are different modal logics with different axioms.
We can start with [the Löb conditions for a provability predicate](https://en.wikipedia.org/wiki/Hilbert%E2%80%93Bernays%E2%80%93L%C3%B6b_provability_conditions#The_conditions).
These conditions correspond exactly to the rules of a modal logic called .

is not the system people usually mean by "provability logic", and by the end of the post you'll see why we want to add more axioms.
But it's enough for the incompleteness theorems, so let's get right to the metamathematics.

## A modal logic analogue of the first incompleteness theorem

For Gödel's first incompleteness theorem, we have to show that the Gödel sentence follows from consistency.

Like I said, we're doing the boring part, so consider the interesting part already accomplished.
Some complicated sentence has been constructed, and we have proved in that is equivalent to .
So we have this theorem, which we'll be using as a premise in the modal logic argument:

For the modal logic machinery to work, we also need a second premise:

This is also a theorem, because any theorem can be wrapped in a provability predicate like that.
If it's a theorem, then it has a proof, and we can Gödel code that proof, satisfying the existential in our provability predicate.

We'll also need another premise: the consistency of arithmetic.
The modal logic has a symbol , which we interpret as the sentence .
Consistency is the claim that has no proof: .

To indicate an argument in modal logic, I'll write premises above the line and the conclusion below, as so:

This means that is a theorem of .

A modal logic analogue of the first incompleteness theorem:

We can also conclude , since it's equivalent.

If is a sentence asserting its own unprovability, then, assuming consistency, it is both true and unprovable.

We have two ways of reading this argument
One is as a conditional in , in which we view as an elementary symbol of the logical language.
But the other is as a conditional in , concerning a sentence , with some complicated internal structure.

From one perspective, we have just written out an argument we can make in in modal logic notation.
But another perspective is that you have prepared input for the decision procedure.
You plug that conditional in, and turn the crank either by hand or with a computer program, and verify it's a theorem.

## The second incompleteness theorem

We certainly don't need modal logic to understand why the Gödel sentence is (assuming consistency) true and unprovable.
It says "I am unprovable", which would be a contradiction if it were provable.
So it's not, which is precisely what it says.

But Gödel's second incompleteness theorem, I have to confess I never understood how to prove it before learning modal logic.

The second incompleteness theorem says that if the system is consistent, then it cannot prove its consistency.

As for the proof, [Wikipedia for example](https://en.wikipedia.org/w/index.php?title=G%C3%B6del%27s_incompleteness_theorems&oldid=1386557566) says you prove it by "formalizing the proof of the first incompleteness theorem within the system" itself.

Well, to be honest, sometimes when I try tracking quotation levels like that in my head, I get lost.
Proving the second incompleteness theorem in was my first real experience of the power of modal logic as a system for tracking quotation levels on paper.

When I told Scott Aaronson that I'd only done the second incompleteness theorem as a modal logic argument, he said something like the Wikipedia article, except starting with "it's just the observation that..."
An observation!

Well, either because he provoked me to think about it harder, or because he explained it better, all was illuminated in a flash of insight.
But what I love about modal logic is that it works even when I'm not thinking hard and talking to a great professor.

I put in the conditional I want to prove, I follow the steps of the decision procedure, and the quotation levels come out clearly numbered on paper.
Like dividing integers, this turns out to be one of those things that doesn't require a flash of insight.

Again, I don't think I can get you doing the decision procedure yourself, but I'll show you the conditional we plug in.

As a premise, consistency: .
As a conclusion, the unprovability of consistency, which is consistency with a in front of it: .

And also, the same premises we used about the Gödel sentence.

## What's missing from

But this argument is weird, right?
Why does the Gödel sentence have to appear in the premises if it's not part of the conclusion?

Really, what we want is just:

That conditional is a theorem, but not a theorem.
So we cannot prove everything we want in using .

To prove that, you need another modal logic system, called .
In the next post, I'll explain what we have to add to to get , and explain how it is, in a sense, the final answer for the logic of the provability predicate.

But even is not the final answer for mechanizing incompleteness theorems.
We actually haven't shown real incompleteness.
We've only shown that is unprovable, but have not shown that its negation is unprovable.
We want to prove that there's a sentence that is neither provable nor refutable, and that will take us beyond .

  
  
[Discuss](https://www.lesswrong.com/posts/TGJZ3qkGnke3kTyBq/mechanizing-metamathematics-with-modal-logic#comments)
