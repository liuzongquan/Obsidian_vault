---
title: "Cancellation Is Not Enough: What Retries Leave Behind in an Overloaded LLM Engine"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08684"
tags: ["vLLM", "重试过载", "请求合并"]
---

# Cancellation Is Not Enough: What Retries Leave Behind in an Overloaded LLM Engine

在vLLM过载实验中证明仅传播取消无法恢复服务，请求合并在未提前中止时可全部投递。

[阅读原文](https://arxiv.org/abs/2611.08684)

## 内容

arXiv:2611.08684v2 Announce Type: replace
Abstract: Clients and proxies in front of an LLM engine retry calls that time out. After a transient overload, these retries can keep the engine from recovering even when calls arrive below its capacity. Since the engine may keep computing for clients that have left, propagating cancellation looks like the natural remedy. In this paper, we test it on vLLM with overload experiments on three open models, and with scheduler traces of one that follow each client attempt to the execution it creates in the engine. We find that with retries on, cancellation alone did not restore service in any run, and only 12-38% of the calls that arrived after the overload were delivered. The traces suggest why: retries that vLLM ran typically started prefill less than half a second before they timed out. Executions that vLLM later aborted took 79-85% of the prompt tokens it computed, and vLLM's prompt-token counter missed a third to half of all computed prompt tokens. A retry budget restored service by shedding retries but left many of the overload's calls undelivered. Request coalescing delivered every call from the overload onward, some late, unless cancellation had already aborted the running execution. Overload controls should thus be judged by the executions that retries add and the calls that clients receive.
