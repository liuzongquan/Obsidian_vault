---
title: "How could we ban RSI?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 68
published: "2026-11-29T12:30:42+08:00"
link: "https://www.lesswrong.com/posts/qcrzFfckWmYLkrvDR/how-could-we-ban-rsi"
tags: ["RSI禁令", "AI研究自动化", "AI治理"]
---

# How could we ban RSI?

文章讨论禁止AI参与AI研究（RSI）的多种可操作路径及执行难点。

[阅读原文](https://www.lesswrong.com/posts/qcrzFfckWmYLkrvDR/how-could-we-ban-rsi)

## 内容

Most people now accept that it could be a problem for AIs to take over more and more of AI research, accelerating AI progress in ways that risk a loss of human control. Now, the question is: **if we wanted to “ban RSI”, how would we actually do it?** Here are some ways that could be operationalized.

## #1: ban all AI use in AI research

The most straightforward approach to banning RSI is with a hammer: simply ban *all* use of AI models inside AI companies, particularly using AI to write code. Ezra Klein popularized this idea, along with the meme of “banning RSI”.

The upside is clear: if enforced, it is a 100% guarantee against RSI. We know it is possible to do AI research without using AIs, because that was how all AI research was done until a few years ago. It would also slow AI progress dramatically, and maybe that's what the AI race needs.

But a blanket ban has two issues. First, it would be hard to enforce. If the ban applies only to AI companies, they would have strong incentives to get around it. Imagine some researchers leave Anthropic and set up Misanthropic, a company that sells code exclusively to Anthropic. Is Misanthropic allowed to use AI to write that code? If not, are you effectively ruling that anyone who sells to AI labs can't use AI either? What about data vendors?

The second issue is that it could be *too* effective. In practice, barring frontier labs from using AI internally comes close to a pause on frontier AI. If you are worried about maintaining a lead at the global frontier, a blanket ban is a much harder sell.

Frankly, I like this policy a lot. I think the enforcement issues are solvable (e.g. you could require that any external products sold to AI labs are not made with AI), and I don't worry that a slowdown might be too effective. It is a useful anchor for discussion. That said, there are more palatable ways to ban RSI that achieve most of the same benefits.

## #2: ban the use of AI in certain AI research tasks

A useful feature of RSI is that the feedback loop is only as strong as its weakest link. If there are many tasks involved in AI research, then progress is bottlenecked by the slowest one. That means we only need to break one link to break the loop. This motivates the second policy: banning AI use in specific AI research tasks.

The leading example would be requiring that frontier-scale experiments are designed and run by human researchers rather than by AIs. Experiments are a key part of how AI research progresses, and they could be dramatically accelerated by AI that is able to design experiments, choose parameters, and interpret results. Requiring humans to run them would cap how fast AI research can go.

The main advantage is that this policy is lightweight. Labs can still use AI across the rest of their workflows, and keep making progress. They are only prevented from *fully* automating AI research. This rule also has an appealing “human in the loop” framing, which echoes safety rules in other industries. For these reasons, I think it is the easiest of these policies to sell to regulators.

But this approach also has two problems. First, the regulated tasks have to be essential, and they have to *stay* essential. If a task is ancillary, then RSI can happen even while that task is done by humans. Even if it is essential, future AI development could shift towards paradigms that don't rely on that specific task. For example, if future development looks more like models directly editing their own weights, then experiments may no longer be a bottleneck, and a regulation banning automated experiments becomes ineffective.

Second, task-specific bans are difficult to define and enforce. You have to draw the line between allowed and disallowed uses of AI. Checking for compliance requires infrastructure, like embedded auditors. That infrastructure is worth having anyway, but it is an extra requirement on top of the RSI ban.

## #3: ban the use of AIs developed after a certain date

If it's hard to decide which uses of AI should be allowed in AI research, a simpler approach would be a cutoff date: no model developed after a specified date may be used internally at AI labs. (With narrow carveouts, e.g. safety testing.)

This policy has a lot going for it, and it is my preferred form of an RSI ban. It involves no fuzzy task boundaries, so it is straightforward to write into law. It is also easy to monitor: auditors only need to check which models are broadly deployed internally and when those models were developed. And as long as existing models can't fully automate AI research, it caps how fast RSI could go.

The main downside is that we might already be too late. Today's models are capable enough that even with a hard freeze on future models, labs might be able to optimize their use of existing models (more inference, better scaffolding) enough to automate AI research. The rule would also need to cover AI labs' vendors; otherwise, the benefits of more capable AI models could still be embodied in their data or RL environments.

A commonly proposed variant of this policy is a *lag* on AI use. Rather than requiring that internally deployed models were developed before a certain date, this would require that they were developed at least a year ago (or six months, or some other window). For example, the AI Futures Project has proposed a nine-month lag, in which labs can only use models for internal research if they finished training at least nine months earlier.

I think this variant is worse than a fixed cutoff date, because it doesn't prevent the use of highly capable models; it only delays their use. Meanwhile, the other policies on this list can place a ceiling on RSI. A lag is still better than no regulation, but we should be more ambitious.

## Complementary policy: internal model logs

Any serious RSI ban requires a detailed understanding of how AI is being used inside AI labs. Without it, a ban is very hard to enforce. That is why any of these bans should be discussed alongside a requirement to keep detailed logs of internal model usage.

This looks like internal model usage being logged and stored in a tamper-evident way, both technically (i.e. tampering with model logs should leave a trace) and legally (i.e. tampering with those logs should be a crime). This mirrors regulated industries like finance, where brokers are legally required to archive emails for years in tamper-evident storage for regulators to access, and destroying those records to obstruct an investigation is a crime.

Internal model logging is a supporting policy to essentially all AI regulations, from safety rules to RSI bans. Logs would show regulators whether risk thresholds are being reached, and whether AI is being used in worrying or illegal ways.

## Do something

None of these policies is perfect, and it's useful to have a menu to pick from. We can prioritize ways to ban RSI based on strength, or political feasibility, or ease of implementation. I prefer the cutoff date version, but any of them is better than doing nothing to prevent the accelerating feedback loop of RSI. The important thing is to move the discussion from "should we" to "how could we".

  
  
[Discuss](https://www.lesswrong.com/posts/qcrzFfckWmYLkrvDR/how-could-we-ban-rsi#comments)
