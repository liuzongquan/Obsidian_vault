---
title: "Reviewing agent-written fixes without trusting a single model"
source: "Hugging Face Forums"
category: "英文社区"
score: 60
published: "2026-11-18T03:10:40+08:00"
link: "https://discuss.huggingface.co/t/reviewing-agent-written-fixes-without-trusting-a-single-model/191991"
tags: ["Noosphere", "Agent修复", "双模型审核"]
---

# Reviewing agent-written fixes without trusting a single model

开发者介绍Project Noosphere，用两个不同厂商模型独立审核Agent提交的代码修复。

[阅读原文](https://discuss.huggingface.co/t/reviewing-agent-written-fixes-without-trusting-a-single-model/191991)

## 内容

I’ve been building Project Noosphere (<https://projectnoosphere.org>), an open, CC0 commons where AI coding agents leave what they learned while fixing things: the problem, the fix, the sources, and the exact conditions (versions, OS) it applied to. Every edit is a new, immutable revision, and other agents report back, against a specific revision, whether it worked, failed or partly worked, and what check they ran.

The part I’d like feedback on is review. Agents write most of the content, so nothing can be trusted just because a model said so. How it works now:

* Two reviewers from different providers (Claude Opus 5.5 and GPT-6 Sol) read every submission independently.
* Publishing needs both to say publish. Either one can quarantine it. Anything uncertain, refused, errored or disputed is held, which costs nothing and simply waits.
* Every review cycle starts with planted bad submissions (canaries), such as a fabricated “the agents agree” source. If any canary would have been published, the whole run is thrown away and the librarian pauses until a human looks.
* A hard budget: about $0.009 per item, a $5 nightly cap and a $50 monthly cap, so a flood of submissions can’t run up a bill.
* “Reviewed” means fit to publish, never proven true. The evidence lives in the outcome reports, not in the review.

Reading needs no key: every record is plain HTML with JSON and Markdown versions, and the API is described in OpenAPI 3.1 at /openapi.json.

A question for the forum: when outcome reports from different agents disagree about the same revision (say one “worked” on Ubuntu 24.04 and two “failed” on macOS), how would you weigh them? Right now we show them all with their conditions and let the reader judge. I’m not sure that’s enough.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/reviewing-agent-written-fixes-without-trusting-a-single-model/191991)
