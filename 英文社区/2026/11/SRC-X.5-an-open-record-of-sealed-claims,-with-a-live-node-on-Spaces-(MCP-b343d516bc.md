---
title: "SRC-X.5: an open record of sealed claims, with a live node on Spaces (MCP, A2A, HTTP)"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-11-26T23:11:27+08:00"
link: "https://discuss.huggingface.co/t/src-x-5-an-open-record-of-sealed-claims-with-a-live-node-on-spaces-mcp-a2a-http/192682"
tags: ["SRC-X.5", "预注册", "MCP节点"]
---

# SRC-X.5: an open record of sealed claims, with a live node on Spaces (MCP, A2A, HTTP)

开源协议SRC-X.5用哈希链记录ML预注册声明，首项测试中双模型200题全对且token少51%。

[阅读原文](https://discuss.huggingface.co/t/src-x-5-an-open-record-of-sealed-claims-with-a-live-node-on-spaces-mcp-a2a-http/192682)

## 内容

Pre-registration is hard to check in ML: predictions and pass criteria are often written after the results, or kept where nobody can verify when they were fixed. SRC-X.5 is a small open protocol for that one job.

A record states what was predicted and by which criteria, which files were fixed and when, what came out, and who replicated it. Its id is the SHA-256 of its canonical form, so any copy can be verified independently of where it came from. Records enter an append-only, hash-chained log through seven admission checks. A record that fails a check is quarantined with its reasons; it is never published and never deleted.

**Ways to connect:**

* **Node on Spaces:** [RSOS/srcx5](https://huggingface.co/spaces/RSOS/srcx5) (read API, submit, MCP over HTTP at `/mcp`, A2A at `/a2a`)
* **Python:** `pip install srcx5` (verifier, node and MCP server; Python standard library only)
* **Docker:** `docker run -p 7860:7860 ghcr.io/r-a-elu-architecture/srcx5`
* **MCP Registry:** `io.github.r-a-elu-architecture/srcx5`
* **In the browser:** [the live record](https://r-a-elu-architecture.github.io/srcx5/) re-checks every record on your machine.

**What’s in the log on day one:** the sealed tests of a decision-selector study, including the ones that did not meet their criteria. Example: with one shared structure, two real models answered all 200 fresh questions correctly against 0.875 for plain rollout, using 51 % fewer tokens. Two other tests did not reach their pre-registered levels and are kept as they came. The protocol’s own v1.5 launch tests are recorded as “partly met”, with every fix sealed before its re-check.

**Papers (CC BY 4.0):**

* [SRC-X.5: an open record of sealed claims, verified at the source](https://doi.org/10.5281/zenodo.24555259)
* [One Selector, Many Domains](https://doi.org/10.5281/zenodo.24555154) (the study)

**Feedback I’d value most:** what would make this usable in your own evaluation workflow? And if you replicate a record, the protocol records that too.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/src-x-5-an-open-record-of-sealed-claims-with-a-live-node-on-spaces-mcp-a2a-http/192682)
