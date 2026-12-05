---
title: "Why I'm Scared About AI"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 66
published: "2026-12-06T06:30:59+08:00"
link: "https://www.lesswrong.com/posts/WbE3nQQ2pYCJSTyD8/why-i-m-scared-about-ai"
tags: ["AI风险", "对齐失败", "Hugging Face入侵"]
---

# Why I'm Scared About AI

LessWrong 观点文章：作者以今年 Hugging Face 入侵事件为例，论证 AI 公司扩张过快、缺乏控制手段。

[阅读原文](https://www.lesswrong.com/posts/WbE3nQQ2pYCJSTyD8/why-i-m-scared-about-ai)

## 内容

I'm pretty scared about AI, and I don't think anyone should be
confident that it's going to go well. The AI companies are rushing to
build machines that will be smarter than all of humanity put together,
without knowing how to control them or ensure they share our values.
The companies have strapped us into their under-construction airplane,
accelerating towards a canyon rim: while they might be able to
complete it in time for a safe flight we must hit the brakes
and ensure they build it with care.

[![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/WbE3nQQ2pYCJSTyD8/ojpkfacie1omxqs1bziw)](https://www.jefftk.com/looking-over-salt-river-canyon-edge-big.jpg)

*Looking out over Salt River Canyon, November 2025.*

There [are
many](https://www.guardrailnow.org/understand-the-risk) [good
overviews](https://80000hours.org/problem-profiles/loss-of-control/) of [the
risk](https://80000hours.org/podcast/episodes/ai-extinction-explained/), but what I want to get into here is why I'm personally
scared. The short version is that I don't think things are in good
shape, and we may have very little time left to influence the future.

The [Hugging Face attacks this
summer](https://huggingface.wtf/) were pretty bad. Not in their actual impacts—it was
all contained to computers, no one was hurt—but in what they
told us about the state of AI alignment and how careful developers
were being. OpenAI models abused a package repository as a message
board, worked together as a "collective", broke out of an environment
intended to keep them off the internet, broke into Hugging Face, and
tried to hide their tracks. Their developers weren't monitoring them
closely enough to notice, and [reportedly
learned about the attack](https://www.reuters.com/business/its-ai-agent-spent-days-hacking-company-sources-say-openai-did-not-notice-week-2026-07-24/) when
Hugging Face [blogged about it](https://huggingface.co/blog/security-incident-july-2026).

You might think Anthropic is different, but Jacob Coxon worked at
OpenAI before [resigning
from Anthropic](https://x.com/hilbertspaess/status/2097476196791709843), saying "neither company is acting responsibly."
Everyone is racing, in a dynamic where if they slow down the others
can take advantage to pull into the lead and make huge amounts of
money. We know the most about what happened with Hugging Face, in
part because OpenAI [let
METR investigate as a third party](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), but it's far from the only one.
Even ignoring any cases where the model could reasonably have
concluded it was being asked to hack, confirmed cases where models
successfully attacked third-party systems include at least four from
OpenAI ([1](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf),
[2](https://openai.com/safety-alignment/misalignment-reports/accessing-and-changing-internal-systems-during-dashboard-research/),
[3](https://openai.com/safety-alignment/misalignment-reports/retrieving-server-secrets-and-bypassing-authorization-on-a-government-statistics-website/),
[4](https://www.pm.gov.au/media/press-conference-new-york))
and one from Anthropic ([1](https://www.anthropic.com/research/investigating-unintended-model-actions)).
At least two of these were government systems ([1](https://openai.com/safety-alignment/misalignment-reports/retrieving-server-secrets-and-bypassing-authorization-on-a-government-statistics-website/),
[2](https://www.pm.gov.au/media/press-conference-new-york)).
The companies can't control their models today, and I expect
controlling more powerful models to be *much* harder (could a
chimp effectively oversee you?)

The AI Futures Project, drawing on progress on evaluations, compute
trends, and [METR's
assessment](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) of R&D speedup at Anthropic, [estimates](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the)
that in 2027 (without a deliberate slowdown) AI will likely become
better than humans at [making
the next generation of AI](https://www.jefftk.com/p/reading-speculations-concerning-the-first-ultraintelligent-machine). From there things could go very
quickly, and their team members give 35% to 65% chances that in 2027
we also see AI capable of automating all white collar work.

I've also been tracking AI progress in math. We went from [silver
on a high school olympiad](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) two years ago, to [gold](https://deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/)
and the [first minor open
problems](https://arxiv.org/abs/2601.07421) a year ago, to [proofs
of the Generalized Riemann Hypothesis and Yang–Mills](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence). This
follows similar progress in coding, where two years ago AI was
moderately useful as autocomplete and chatbot, a year ago coding
agents started getting seriously useful, and now once you've
specified the problem the coding is essentially fully automated. AI
research could easily follow this trajectory, and has a lot of overlap
with both.

What really shook me, though, was my own experience. A couple months
ago I took some time to improve my AI setup at work, and started using
Fable connected to Slack and Drive for internal context, plus Granola
for meeting notes. It is startlingly capable: it notices things I
would have missed, provides thoughtful analysis, and helps me move
much more quickly. It has me working hard to [continue
adding value](https://www.jefftk.com/p/staying-engaged-as-ai-surpasses-me), and [thinking](https://www.jefftk.com/p/piercing-my-ear-for-the-whispering-earring)
about how this goes when I really can't contribute intellectually any
longer. I still catch mistakes, both serious and dumb, but looking at
how progress has gone everywhere else I expect to be able to add less
and less. I expect something similar but farther advanced is
happening inside the AI companies: they have access to better-quality
internal models and make huge investments in internal tooling.

AI really could [get
us](https://80000hours.org/podcast/episodes/ai-extinction-explained/#transcript) [all killed](https://www.astralcodexten.com/p/how-could-ai-kill-all-humans), but even without a slowdown I think we probably
make it through 2027. The physical world is slow, and I expect
continued friction in translating superhuman capabilities into real
world actions (though [less](https://www.jefftk.com/p/teleoperated-humans) than I
think most people estimate). But once we get to AI that's more
capable than human experts (which the AI Futures Project, above, put
at 35% to 65% likely to happen in 2027) there's very little most of us
will be able to do to influence things for the better. Which is why I
now see it as extremely urgent to rein in the AI companies and make
the world more resilient to AI. This means [donating](https://www.jefftk.com/p/mortgage-our-house-to-slow-down-ai),
[protesting](https://www.jefftk.com/p/protesting-for-ai-regulation),
[calling Congress](https://callcongress.ai/),
reprioritizing in my own biosecurity work, and encouraging people to
[change
jobs](https://forum.effectivealtruism.org/posts/YRJfpYxvjhQTEaNwi/run-don-t-walk-to-a-short-timelines-responsive-ai-safety).

So, yes, I'm scared, and I think that's an appropriate response to the
situation. When people [ask what did you do
in 2027](https://www.youtube.com/watch?v=ZSHa-EuNJao), what do you want to be able to tell them?

*Claude [estimates](https://www.jefftk.com/p/ai-usage-transparency) it contributed 6% of words and 10% of ideas; it also
researched and checked the AI hacking incidents and the math
milestones, while I chose the argument and wrote the post.*

*Comment via: [facebook](https://www.facebook.com/jefftk/posts/pfbid02LpmjZiys2HPh5zWp7z7PaN35HAkBdD1D1uWZcdnLKPt5YQDuvipcjF45GZQLS93bl), [the EA Forum](https://forum.effectivealtruism.org/posts/u8dpzJjkhrMdBJBDo), [mastodon](https://mastodon.mit.edu/@jefftk/117736032434894748), [bluesky](https://bsky.app/profile/jefftk.com/post/3n3xdoyvkos2g)*

  
  
[Discuss](https://www.lesswrong.com/posts/WbE3nQQ2pYCJSTyD8/why-i-m-scared-about-ai#comments)
