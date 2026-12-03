---
title: "When will it become safe to defer to AI?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 66
published: "2026-12-03T12:36:06+08:00"
link: "https://www.lesswrong.com/posts/RydL9hcCDaiLAqX5E/when-will-it-become-safe-to-defer-to-ai"
tags: ["AI委托", "偏好变化", "AI安全"]
---

# When will it become safe to defer to AI?

文章探讨人们何时可以安全地把决策交给 AI，指出部分场景下委托会妨碍偏好更新。

[阅读原文](https://www.lesswrong.com/posts/RydL9hcCDaiLAqX5E/when-will-it-become-safe-to-defer-to-ai)

## 内容

***Intro***

People increasingly defer decisions to AI. I expect this to increase both in amount and scope going forward; people will defer *more* decisions, and more *important* decisions to AI. Those working closely on these topics are planning how deference to AI should go ([here](https://www.lesswrong.com/posts/vjAM7F8vMZS7oRrrh/how-do-we-more-safely-defer-to-ais), [here](https://www.lesswrong.com/posts/YuMr6kbstuieQHkGj/types-of-handoff-to-ais)). A question such work seems to pose is when it will be safe to hand off decisions to AI. 

In this post, I will argue that for some domains, it may never be a good idea to hand off decisions – not because AI isn’t able to do the task or is misaligned – but because while doing tasks, we often change our preferences in ways that we are happy with in retrospect; and deploying AI in these tasks would prevent us from updating our preferences. 

***When will it become safe to defer to AI?***

A view that one could hold is that it will be safe to defer an activity or decision to AI once it acts in “the way we want it to”. To me, that breaks down into 1) understanding my goal and 2) being able to execute on it. For example, if I want AI to recommend to me a cheap and closeby hairdresser. It’s conceivable that AI both understands my goal, and is able to execute on it. So it is ‘safe’ to defer to AI on this. 

Now imagine a situation in which I had not deferred to AI. I go on various websites of hairdressers, and click on one that’s a bit further away. I see that they are advertising service X. I come to conclude that actually, I’d really like service X, and am willing to give up some cheapness and closeness for this service. I could not have pre-specified this, because that preference only evolved by *engaging with* the decisionmaking process. Hence, though it was ‘safe’ to defer to AI, the outcome might be suboptimal with respect to my preferences. Of course, in this example my preferences changed. So you might say, the AI did not do a suboptimal job with respect to my *specified preferences*. I think that’s true, and it’s where my worry lies: 

Human preferences change as we engage with decisions and arguments. Often, throughout a decision process, our goals slightly change. I cannot *pre-define* my goal because deep engagement from the decision making process forms my preferences, by updating my beliefs about feasibility, the decision space, tradeoffs etc. Deferring to AI skips this process, and means that we would optimize with respect to our ‘best first guess’ goals, as opposed to our goals after thinking about a topic for longer. 

I of course don’t think this is a big issue for the hairdresser example. However, it has larger implications for deploying AI in strategic, value-laden and political contexts. 

***Higher stakes***

Consider an economic policy decision being made. Representatives from various political parties must come to a consensus. In the future, we could probably get some ASI-magic that guarantees an optimal consensus policy *given the preferences in the group.* However, this could be a counterfactually suboptimal solution, compared to the world in which humans had gone through the consensus-building themselves. Because the former assumes static preferences, while the latter allows preferences to evolve throughout the process. 

Concretely, Emma prefers a certain policy because of how it maximizes the efficiency of resource allocation. Alex contends that the policy does a good job at optimizing for efficiency, but points out that it has negative effects on equality and explains why he thinks that matters. After debating for a while, Emma is convinced that optimizing for efficiency while considering equality is an improvement for societal outcomes over strictly optimizing for efficiency. 

Importantly, Emma didn’t change her view on *whether* the new policy better optimizes for efficiency. It doesn’t. But she changed her mind on whether they should be optimizing for efficiency. Engaging in the decision-making process changes preferences and goals. If AI had found the ‘optimal’ policy with respect to the group’s preferences, it would have been a mix of relatively *uninformed* preferences. Once humans engage with the topic, they become informed and change their preferences. And it’s quite likely that Emma would say that she’s happy about the way in which her preferences changed. 

The AI-suggested consensus policy might in simplified terms have been some type of weighted average of Emma’s and Alex’s preferences. However, this would have been a consensus of their less informed preferences. In retrospect, the optimal policy might have skewed more toward Alex’s preference, because engaging more deeply with the topic made Emma change her mind about what is best. Hence the policy should have leaned more in a certain direction, in a way that the deliberation process captures, but the outsourcing to AI fails to. The ‘optimal’ consensus of their less informed preferences would have been suboptimal in retrospect, given their more informed preferences later, 

One could imagine an AI which will be able to predict how our preferences change, and find a consensus that incorporates how beliefs *would* update during deliberation. However, even if this would result in a similar outcome as if the humans had gone through the process themselves, the humans would not undergo the corresponding change in beliefs, which may itself be valuable beyond the immediate decision. 

Something I’ve not thought a lot about, but would be interested to explore further is to what extent outsourcing decision making to AI prevents moral progress in humans by bypassing these opportunities for people to update their beliefs and preferences. 

***Overall point***

As people outsource and defer increasingly to AI, we should think critically about which tasks would have the same outcomes when performed by a human and AI, and which tasks have value in shaping the outcome throughout the process, in ways that can’t easily be anticipated beforehand. In some domains, as with the hairdresser example, the stakes aren’t very high in having the AI optimize with respect to my static, not-all-things-considered preferences. However in more political, strategic and value-laden domains, we might not want AI to act on our more naive initial preferences, and preclude updates to our preferences from going through the decision process.

  
  
[Discuss](https://www.lesswrong.com/posts/RydL9hcCDaiLAqX5E/when-will-it-become-safe-to-defer-to-ai#comments)
