---
title: "\"Recursive Self-Improvement\": 18 years later"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-12-02T15:57:35+08:00"
link: "https://www.lesswrong.com/posts/YbYZjyBazbCGokcdD/recursive-self-improvement-18-years-later"
tags: ["递归自我改进", "Yudkowsky", "AI-Foom辩论"]
---

# "Recursive Self-Improvement": 18 years later

LessWrong回顾Yudkowsky提出递归自我改进概念18年后的演变，梳理旧文与定义源流。

[阅读原文](https://www.lesswrong.com/posts/YbYZjyBazbCGokcdD/recursive-self-improvement-18-years-later)

## 内容

Exactly 18 years ago, Eliezer Yudkowsky wrote a post titled "[Recursive Self-Improvement](https://www.lesswrong.com/posts/JBadX7rwdcRFzGuju/recursive-self-improvement)" as part of the [AI-Foom Debate](https://old-wiki.lesswrong.com/wiki/The_Hanson-Yudkowsky_AI-Foom_Debate?_ga=2.79542102.351657269.1795388059-666648101.1742793826) he had with Robin Hanson.

This was not the literal birth of the term: Yudkowsky had been using the coinage since [at least 2001](https://intelligence.org/files/CFAI.pdf), and had written about the topic even earlier (e.g. as "seed AI"). And I'm obliged to mention that the concept was first articulated by I.J. Good in a [1965 paper](https://gwern.net/doc/ai/1966-good.pdf):

> Let an ultraintelligent machine be defined as a machine that can far surpass all the intellectual activities of any man however clever. Since the design of machines is one of these intellectual activities, an ultraintelligent machine could design even better machines; there would then unquestionably be an “intelligence explosion,” and the intelligence of man would be left far behind.

Nevertheless, RSI effectively has come into its own now, so perhaps we could anoint it as an adult.

Out of personal interest, I've been leafing through some of these old writings on RSI (such as the AI-Foom Debate and [Intelligence Explosion Microeconomics](https://intelligence.org/files/IEM.pdf)) to see what's changed.

For context, the debate was about the speed of takeoff from the first AGI, with Hanson essentially saying that while post-AGI would be fast, it would not be categorically different from the general speed-ups one saw in history, such as the industrial revolution. Hanson [pointed](https://www.overcomingbias.com/p/engelbarts-uberhtml) to Douglas Engelbart, whose 1968 "[Mother of all Demos](http://en.wikipedia.org/wiki/The_Mother_of_All_Demos)":

> featured the first computer mouse the public had ever seen, as well as introducing interactive text, video conferencing, teleconferencing, email and hypertext

Yet despite making so many new computer tools that could help Engelbart and his team make even better tools, they did not "Foom". Hanson and Yudkowsky go on like this, listing historical examples of improvements leading to further improvements, Yudkowsky arguing that these were "[insufficiently recursive](https://www.lesswrong.com/posts/NCb28Xdv7xDajtqtS/engelbart-insufficiently-recursive)" but not cleanly spelling out the difference with self-improving AI.

This has obvious parallels to today, where almost everyone agrees that full-blown RSI would be dangerous, but can't agree on a categorical definition (cf. Dean Ball on ["weak recusion" vs "strong recursion"](https://www.hyperdimensional.co/p/iron-makes-iron)). This sucks because:

* People who remain skeptical of full-blown RSI don't have any bright-line indicators for when they should change their minds.
* Banning RSI cleanly may require a categorical definition.

In any case, in "[Recursive Self-Improvement](https://www.lesswrong.com/posts/JBadX7rwdcRFzGuju/recursive-self-improvement)" Yudkowsky takes another stab at this problem:

> So I shall stratify this causality into levels - the [boundaries](https://www.lesswrong.com/lw/o0/where_to_draw_the_boundary) being semi-arbitrary, but you've got to draw them somewhere:
>
> * "Metacognitive" is the optimization that builds the brain - in the case of a human, natural selection; in the case of an AI, either human programmers or, after some point, the AI itself.
> * "Cognitive", in humans, is the labor performed by your neural circuitry, algorithms that consume large amounts of computing power but are mostly opaque to you.  You know what you're seeing, but you don't know how the visual cortex works.  The Root of All Failure in AI is to underestimate those algorithms because you can't see them...  In an AI, the lines between procedural and declarative knowledge are theoretically blurred, but in practice it's often possible to distinguish cognitive algorithms and cognitive content.
> * "Metaknowledge":  Discoveries about how to discover, "Science" being an archetypal example, "Math" being another.  You can think of these as reflective cognitive content (knowledge about how to think).
> * "Knowledge":  Knowing how gravity works.
> * "Object level":  Specific actual problems like building a bridge or something.

*As I understand*, his argument is that AI self-improvement affects the first two points, whereas previous feedback loops only acted on the latter three. For example, the first replicator was a Big Deal because it set natural selection in progress, and that was a constant for the next four billion years. Similarly, humans can actively improve their (meta)knowledge but not their underlying brain algorithms (e.g. things like Hebbian learning or predictive coding).

How does this 5-way taxonomy hold up in 2026 AIs?

*Arguably* "knowledge" vs "cognitive" maps to "feature" vs "circuit" in a neural network (e.g. we can sometimes edit knowledge with things like [ROME](https://arxiv.org/abs/2202.05262), idk of any equivalent with circuits?). "Metacognitive" perhaps refers to classical SGD vs Adam vs Muon. I don't know of any distinction between "metaknowledge" vs regular "knowledge."

But are these distinctions even helpful? The real cruxes seem to be about the *speed* of the feedback loops in modern AI training pipelines, and this is why "RSI" remains elusively a matter of degree rather than kind.

  
  
[Discuss](https://www.lesswrong.com/posts/YbYZjyBazbCGokcdD/recursive-self-improvement-18-years-later#comments)
