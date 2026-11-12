---
title: "Agentmetry: an open-source record of what your coding agent did on your machine Category: Show and Tell"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-13T01:37:57+08:00"
link: "https://discuss.huggingface.co/t/agentmetry-an-open-source-record-of-what-your-coding-agent-did-on-your-machine-category-show-and-tell/191787"
tags: ["Agentmetry", "审计日志", "Claude Code"]
---

# Agentmetry: an open-source record of what your coding agent did on your machine Category: Show and Tell

开源工具 Agentmetry 以 Apache 2.0 记录编码 Agent 的工具调用，哈希链日志并标记可疑调用序列。

[阅读原文](https://discuss.huggingface.co/t/agentmetry-an-open-source-record-of-what-your-coding-agent-did-on-your-machine-category-show-and-tell/191787)

## 内容

If you let Claude Code, Codex or Cursor run commands for you, there is usually no record afterwards of what they actually ran. Agentmetry is an open-source recorder for that (Apache 2.0). It hooks into the agent, writes every tool call to a local hash-chained log, and flags sequences of calls that look like an attack. Nothing leaves your machine unless you forward it.

Try it with nothing installed:

```
uvx agentmetry demo
```

The demo replays a short session, shows a detection firing, then edits the log and shows `verify` failing.

Two of the detections involve the Hub, because agents use it like any other download source:

* **A file fetched from [huggingface.co](http://huggingface.co), then run.** If an agent downloads a file from `huggingface.co` with `curl`, `wget` or `Invoke-WebRequest`, and a later command runs a script (`python x.py`, `bash x.sh`, `python -c`), that pair is flagged. GitHub raw files, gists and pastebin are treated the same way. Package managers are not.
* **A token read, then a cloud CLI.** Reading a credential, for example by expanding `$HF_TOKEN` or `$HUGGING_FACE_HUB_TOKEN`, followed in the same session by `hf`, `huggingface-cli`, `aws`, `gcloud` or `kubectl`, is flagged as critical. Neither call is unusual on its own. The order is what matters.

What it does not do: it records what the agent reported through its hooks, so it is a record, not a sandbox, and it does not stop anything by default. `hf download` on its own is not treated as a staged fetch.

The rules are in the repo under `apps/orchestrator/agentmetry/core/audit/detection/`: [GitHub - blitzcrieg1/agentmetry: Open-source security for AI coding agents: record, detect and block at the tool boundary, with a verifiable audit trail in the SIEM you already run. · GitHub](https://github.com/blitzcrieg1/agentmetry)

A question for anyone here who runs agents against the Hub: what does an agent do in your workflow that you would want to see afterwards and currently can’t? And if one of these two rules would fire on something you do every day, I’d like to know that too.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/agentmetry-an-open-source-record-of-what-your-coding-agent-did-on-your-machine-category-show-and-tell/191787)
