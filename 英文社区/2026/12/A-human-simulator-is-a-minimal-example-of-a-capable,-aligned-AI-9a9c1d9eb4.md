---
title: "A human simulator is a minimal example of a capable, aligned AI"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-02T11:27:47+08:00"
link: "https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned"
tags: ["人类模拟器", "对齐", "LLM"]
---

# A human simulator is a minimal example of a capable, aligned AI

文章论证以LLM微调出忠实模拟特定人类的AI，可作为一种能力足够且天然对齐的AI方案。

[阅读原文](https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned)

## 内容

An LLM is an [alien mind](https://openai.com/index/an-alien-mind/). It may think very differently from us, making it famously difficult to align.

What if we simply bypassed this problem with an AI that simulates what a human would do as closely as possible? That AI would, in some sense, be trivially aligned to that human.

Creating a human simulator might not be so hard. A pre-trained LLM is already an approximate [simulator](https://www.lesswrong.com/posts/vJFdjigzmcXMhNTsx/simulators) of real-world humans. With a bit of extra training on top, we could get a model that robustly simulates any *particular* human. This is essentially Gwern’s “Guardian Angels” proposal.[[1]](https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned#fnd2e82kpynsg)

In his essay, Gwern extensively discusses the benefits of such an AI. Without recapitulating that essay, I’ll discuss two additional points:

* While a human simulator may not be maximally capable, it would be more than enough to produce radically transformative benefits to society.
* While a human simulator may be significantly safer than the AIs we’d get on the current trajectory, powerful human simulators could still be very harmful and destabilizing, and careful society-wide discussion about how to deploy them would be warranted.

For the purposes of this discussion, I’ll assume that our human simulator can faithfully simulate any given human performing any cognitive task. Like an LLM, the human simulator can work much more quickly and cheaply than a human, and many copies of it can run at once.

Also, I’ll assume a world in which all the most capable AIs are pure human simulators. Of course, labs could simply use RL to train a human simulator into something more useful (and more alien). But I’ll suppose that there’s enough political will to enforce a strict global mandate against modifying human simulator AIs.

Whether or not this scenario is realistic, it’s an interesting proof-of-concept of a world with highly capable, aligned AIs.

## A human simulator could be highly capable

A human simulator could speed up progress on any intellectual problem. If the human simulator runs 10× as fast as a human, and a world-class team of humans could solve an important problem in 10 years, you could simulate that team to get that problem solved in just one year (modulo time spent running experiments). By simulating several coordinating copies of that team, you could get it done far faster.

A human simulator would accelerate human progress, but it would only accomplish feats that humans could eventually do themselves. Perhaps certain important technological advancements rely on alien concepts that only a wildly superintelligent AI could even conceptualize.

…Is that even true? It’s unclear to me. Humanity is pretty smart.

I doubt we’d need a godly superintelligence to tackle the problems the world really needs to solve: curing diseases, creating cleaner and cheaper sources of energy, inventing new gadgets, and so on.[[2]](https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned#fnkatybgv158) Personally, I think a country of mere human-level geniuses in a data center would produce more than enough wonders to keep me happy.

## A human simulator would be relatively safe, but still harmful

Compared to the world’s current trajectory, a world of only human simulator AIs isn’t as prone to negative externalities. Since each human simulator is trivially aligned to an individual, AI alignment would be solved, in some sense. However, even this world would be far from ideal.

While a simulacrum of a human ultimately does whatever that human would have done, it experiences much more subjective time and can do much more than the human it simulates. So humans wouldn’t necessarily fully understand the decisions made by their simulacrum, and they wouldn’t experience making them. While this is closer to true self-determination than a world where a singleton AI makes every important decision, it still may not be satisfying to many humans.

The previous paragraph optimistically assumed that each human would delegate work to a simulacrum of themselves. But in practice, human simulators might predominantly simulate only a few humans: those with vast funds or incredible skills. Humans with access to large amounts of funding could pay to run millions of instances of their own simulacrum, pursuing whatever goals they deem most important. Rank-and-file AIs would mostly be simulacra of the most skilled humans in the relevant field; when any person’s labor can scale up arbitrarily, organizations will only want to hire the best of the best.

These people (or rather, their simulacra) would have an even more enormous influence on the world than they do today. The most effective executives could license out their simulacrum to hundreds of companies at once, where they could fill not only the role of CEO, but nearly every managerial role. A dictator could replace any political official they distrust with a simulacrum of themselves. Even rank-and-file AIs would sometimes have opportunities to exercise power: for instance, a bureaucrat AI’s interpretation of the law could be subtly colored by the ideology of the human it’s simulating, which could have large aggregate effects if every bureaucrat is identical.

Ideally, these problems could be mitigated with policy. For example, one blunt instrument would be to simply limit the amount that any one simulacrum can be used (perhaps with [cap-and-trade](https://en.wikipedia.org/wiki/Emissions_trading)). In any case, I believe it would be irresponsible to deploy powerful human simulators without carefully considering the risks and getting broad buy-in from society.

But most dangers of the human simulator world also apply to our world’s current trajectory. In both worlds, humanity is in a race to the bottom, handing off more and more of their work to one of a few AIs. But in the real world, the values and tastes of those AIs don’t necessarily reflect their human principals, or even the powerful humans who oversaw their creation—they’re alien and unpredictable, representing no human at all.

This thought experiment suggests that even if we could robustly align AIs to individual human beings, our situation would be greatly improved, but far from perfect.

1. **[^](https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned#fnrefd2e82kpynsg)**

   I’m also drawing from [*Age of Em*](https://en.wikipedia.org/wiki/The_Age_of_Em) by Robin Hanson, my old post [LLMs as amplifiers, not assistants](https://www.lesswrong.com/posts/cR3fZMpa5DL6dLu9y/llms-as-amplifiers-not-assistants), and [Gradual Disempowerment](https://gradual-disempowerment.ai/).
2. **[^](https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned#fnrefkatybgv158)**

   Maybe “narrowly superintelligent” AIs like AlphaFold or WeatherNext are necessary to solve certain problems that humans are very ill-equipped for. Or maybe even humans could predict protein folds and weather patterns, with enough time? I’m not sure.

  
  
[Discuss](https://www.lesswrong.com/posts/9kG2RrnAyiesHJtdB/a-human-simulator-is-a-minimal-example-of-a-capable-aligned#comments)
