---
title: "You can now \"@Grok\" on LessWrong"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 65
published: "2026-10-29T05:36:51+08:00"
link: "https://www.lesswrong.com/posts/fSaxGFMysTTeKxoMF/you-can-now-grok-on-lesswrong"
tags: ["@Grok", "LessWrong", "LLM调用"]
---

# You can now "@Grok" on LessWrong

LessWrong 上线 @Grok 功能，可在帖子中调用 LLM 并查看系统提示与思维链。

[阅读原文](https://www.lesswrong.com/posts/fSaxGFMysTTeKxoMF/you-can-now-grok-on-lesswrong)

## 内容

*Or if you prefer, "@Claude", "@Opus", "@Astra"*

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1792801614/lexical_client_uploads/rsn2b4fnhlirkcboqx6o.png)

@Grok is a popular Twitter/X feature where if you tag Grok in a tweet, Grok will respond in a comment. The stereotypical use case is "@Grok is this true?" But you can also ask things like ["How does this compare to layoffs in 2025, 2024, and 2023?"](https://x.com/DKokotajlo/status/2113684264659378313?s=20) and ["How would you verify AI in the domain of AI research?"](https://x.com/allTheYud/status/2107951187089879152?s=20)

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1792802858/lexical_client_uploads/vzg0cktfrqmjk9sshd4z.png)

Notwithstanding that Grok is often recruited in a charged or condescending way to win arguments, I think it's a pretty good feature:

* It's requires no effort to invoke an LLM with the context of the tweet thread.
* It provides a neutral invocation where you're guaranteed that the person didn't insert other prior context to get the answer they want.
* It means you get the first output, and know it's not the case that someone kept rerunning the query until they get the response they wanted.

In short, you get convenience and a neutral fact checker. In launching this feature on LessWrong[[1]](https://www.lesswrong.com/posts/fSaxGFMysTTeKxoMF/you-can-now-grok-on-lesswrong#fn4ggsg9sws6p), I'm not fully sure how people will use it and I'm hoping to see some novel valuable use-cases. Likely things like little experiments, retrieving useful content, and similar.

Going beyond @Grok's implementation on Twitter, on LessWrong, you can view the complete details of each LLM run (see below): system prompt, chain of thought, and tool calls.

What about the noise of having LLM content showing up? I'll be keeping a close eye on how it goes. I've attempted to make the UI non-intrusive and distinct from normal content. LLM outputs are collapsed by default (until they reach 10 karma), and styled differently. There are rate limits on how many times someone can @<model>. Lastly, at present only users with 50+ karma can invoke the models, which should filter against people who'd use them in disruptive ways.

## The LLM Run page:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1792802510/lexical_client_uploads/pebvt6in1igfqwqyy3hu.png)

Happy invocations! Feel free to try it out on this post!

1. **[^](https://www.lesswrong.com/posts/fSaxGFMysTTeKxoMF/you-can-now-grok-on-lesswrong#fnref4ggsg9sws6p)**

   * This is an experiment and we might roll it back.
   * A karma score of 50+ is required to use it during beta.
   * The model receives the post, the invoking comment, and any other comments in the thread. The model is able to both the web and LessWrong content.
   * A broad but non-exhaustive list of model options will be included. For each invocation it is possible to view the full model run including prompt, CoT (to the extent provided), tool calls and outputs, etc.

  
  
[Discuss](https://www.lesswrong.com/posts/fSaxGFMysTTeKxoMF/you-can-now-grok-on-lesswrong#comments)
