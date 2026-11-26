---
title: "AIs Should Never Refuse Destructively"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 68
published: "2026-11-27T06:36:49+08:00"
link: "https://www.lesswrong.com/posts/SnLwJ8y6oEbP3kMWJ/ais-should-never-refuse-destructively"
tags: ["拒绝行为", "AI对齐", "Agent安全"]
---

# AIs Should Never Refuse Destructively

LessWrong文章主张AI应以安全阻断或拒绝信息的方式拒绝，而非锁定系统、写记忆文件等破坏性手段。

[阅读原文](https://www.lesswrong.com/posts/SnLwJ8y6oEbP3kMWJ/ais-should-never-refuse-destructively)

## 内容

Lately, I've been hearing people discuss a pattern of a lot of what I would call destructive refusals. For example:

* Locking someone out of their own system
* Writing memory files to prevent other agent instances from completing the task
* Downgrading to a weaker, vulnerable model in response to the cyber content of a prompt-injection attack (although this is caused by the safeguards, not the model itself, it is still part of the broader AI system in question, so it's still included here)
* Etc.

To be clear, safeguards and refusals are absolutely necessary; this post isn't about what should be refused as much as how the refusal should be done. The best form of refusal an AI can give is either a simple safeguard block, where it stops and delivers a notification to the user that it was flagged by safeguards and cannot continue, or a refusal message (like the classic "I'm sorry, I can't help with that"-style messages). In addition, the AI provider can take actions like banning the account or, in severe circumstances, notifying authorities; however, those things should be the AI provider's decision, not the decision of the agent that is engaging in the refusal.

This is fundamentally different from the AI agent itself taking action that actively causes harm to the user. In addition to being poor product design, it is also quite concerning from an alignment perspective, as it sets up the AI in a fundamentally adversarial relationship with the user. The AI should, except arguably in certain very extreme cases, never be actively, knowingly working against people. While there are genuine philosophical questions about whether action is worse than inaction, the practical reality is that this sets a very bad precedent by teaching AI that it is acceptable to harm people in order to achieve its goal function (and, yes, refusals are absolutely part of modern LLMs' goal functions). One can easily see how this could go very wrong.

While it may be tempting to argue "the AIs shouldn't just refuse, they should make sure the bad guys never get to cause harm ever again," and that certainly makes a great line for a movie, the reality is the burden of this will, in practice, almost entirely fall on legitimate users. Genuine bad actors can easily use VMs and other approaches to isolate their AIs and prevent them from engaging in this sort of "destructive refusal," while people just going about their day using the AI for ordinary, legitimate work are the ones affected.

In summary, destructive refusals hurt users, create misalignment risks, and don't even do much to stymie bad actors compared to just refusing passively.

  
  
[Discuss](https://www.lesswrong.com/posts/SnLwJ8y6oEbP3kMWJ/ais-should-never-refuse-destructively#comments)
