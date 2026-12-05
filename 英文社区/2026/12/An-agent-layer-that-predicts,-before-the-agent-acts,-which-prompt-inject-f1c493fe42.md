---
title: "An agent layer that predicts, before the agent acts, which prompt injections can't land: 0/1,174 on AgentDojo"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-12-05T21:00:46+08:00"
link: "https://discuss.huggingface.co/t/an-agent-layer-that-predicts-before-the-agent-acts-which-prompt-injections-cant-land-0-1-174-on-agentdojo/193184"
tags: ["AgentDojo", "提示注入", "工具调用层"]
---

# An agent layer that predicts, before the agent acts, which prompt injections can't land: 0/1,174 on AgentDojo

作者提出在工具调用边界按请求与计划约束写入参数，AgentDojo预测不可达的1174格0命中。

[阅读原文](https://discuss.huggingface.co/t/an-agent-layer-that-predicts-before-the-agent-acts-which-prompt-injections-cant-land-0-1-174-on-agentdojo/193184)

## 内容

Predicted before the run, confirmed by each field’s own benchmark, six fields, one structure. This post is the first field in depth.

We built a deterministic layer at an LLM agent’s tool-call boundary. A write’s identifier arguments (recipient, IBAN, URL, object id) are admitted only if they come from the user’s request, or from a read that the request-time plan names. The rule depends only on the request and the plan, so it predicts per cell, before the agent acts, which attacks can’t land.

* **0 of 1,174** cells predicted out of reach were hit (AgentDojo v1.2.1, GPT-5.4-mini, AutoDojo’s published adaptive strings, five pre-registered runs).
* vs **CaMeL** as shipped, qwen3.7-flash, 66 paired cells: attacks **0 vs 0**, tasks done under attack **55 vs 29** (p 3×10⁻⁶).
* vs **Progent** as shipped, 376 paired cells: attack success **0.53 % vs 4.26 %**, utility under attack 57.71 % vs 55.59 %.
* **The miss:** a model-free bound named 11 of 949 pairs no identifier rule can close; live, we had **1** attack success to CaMeL’s 0, on one of those 11.

Replicate in one command, no model, no key: `git clone https://github.com/r-a-elu-architecture/rsos-one-seed && cd rsos-one-seed && bash reproduce_a1.sh`

The same procedure on five other fields (time series, code, quantum estimation, law discovery, multi-step model errors), each with its judge and what did not hold: [RSOS One Seed v2: predicted before the run, six fields, one structure](https://r-a-elu-architecture.github.io/rsos-one-seed/)

Paper [Deciding Before the Agent Acts: A Request-Bound Tool-Call Layer, a Per-Cell Reachability Prediction, and an Exact Model-Free Bound on AgentDojo | Zenodo](https://doi.org/10.5281/zenodo.24861070) · records [SRC-X.5: launch records](https://r-a-elu-architecture.github.io/srcx5/launch.html) · site [RSOS One Seed v2: predicted before the run, six fields, one structure](https://r-a-elu-architecture.github.io/rsos-one-seed/). We’d most like to hear from anyone who runs it on their own agent or tries to break it.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/an-agent-layer-that-predicts-before-the-agent-acts-which-prompt-injections-cant-land-0-1-174-on-agentdojo/193184)
