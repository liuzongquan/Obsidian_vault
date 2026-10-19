---
title: "On the Tip of the Tongue: First-Token Cueing as a Behavioral Probe of Recall Failures in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23400"
tags: ["首token提示", "事实回忆", "LLM错误"]
---

# On the Tip of the Tongue: First-Token Cueing as a Behavioral Probe of Recall Failures in LLMs

论文发现许多闭卷错误是首token回忆失败，提示首token可纠正部分错误。

[阅读原文](https://arxiv.org/abs/2610.23400)

## 内容

arXiv:2610.23400v1 Announce Type: new
Abstract: Large language models often answer factual questions incorrectly in closed-book settings, and such errors are usually attributed to missing knowledge. Yet models often encode answers they fail to produce. We show that many closed-book errors are first-token recall failures: the model commits to a wrong first token, but once given the right one it completes the answer and often recognizes it as correct. We study this with First-Token Cueing, a behavioral probe that prefills the response with the first token of the gold answer. Model uncertainty peaks at the first answer token, where it already predicts correctness, and among gold prefixes of any length the first token alone accounts for the largest share of recovered errors. Across 16 open models, this one token corrects between a fifth and a half of the errors on multi-token answers in English QA and improves accuracy in all seven languages of a multilingual benchmark. Most of the errors it corrects are also solved by the model's own sampled reasoning, a criterion for encoded knowledge, and models recognize correct starts they do not produce: they continue a correct start more confidently than an incorrect start of the same answer type and prior probability, yet rarely find it without the gold answer. These results locate a recoverable class of factual errors at the first decoding step, where inference-time methods may gain the most.
