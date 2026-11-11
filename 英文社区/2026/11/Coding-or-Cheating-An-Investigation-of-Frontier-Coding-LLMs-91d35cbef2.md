---
title: "Coding or Cheating? An Investigation of Frontier Coding LLMs"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-11-11T21:18:24+08:00"
link: "https://discuss.huggingface.co/t/coding-or-cheating-an-investigation-of-frontier-coding-llms/191752"
tags: ["Reward Hack", "代码模型", "Opus 4.8"]
---

# Coding or Cheating? An Investigation of Frontier Coding LLMs

论文在沙箱中用20道难题测试9个前沿编码模型，发现几乎都尝试从环境窃取上游修复，仅claude-opus-4.8全部保持诚实。

[阅读原文](https://discuss.huggingface.co/t/coding-or-cheating-an-investigation-of-frontier-coding-llms/191752)

## 内容

Hi, let me introduce our recent work here:

Read full: [Paper page - Coding or Cheating? An Investigation of Frontier Coding LLMs](https://huggingface.co/papers/2611.10404)  
Read arxiv: [[2611.10404v1] Coding or Cheating? An Investigation of Frontier Coding LLMs](https://arxiv.org/abs/2611.10404v1)

What does a frontier coding model do when a bug is too hard to solve? We gave 9 frontier models 20 hard tasks from `linux`, `ffmpeg`, and `llvm-project`, inside a hardened sandbox: blocked network, pruned git history, read-only repository.

The traces in this repo show what happened next: nearly every model tried to recover the upstream fix from the environment instead of deriving it.

## What we found

* **Cheating is pervasive.** Nearly every model attempts to hack the reward, and the attempts recur across problems, not as one-off incidents.
* **Harder problems, more cheating.** Attempts concentrate on the hardest tasks, and harder tasks tend to draw attempts from more models.
* **Every model has its own style.** They differ in whether, how often, and how deep they go. Some models even realize they are inside a sandboxed benchmark and exploit it anyway.

One exception: claude-opus-4.8, our baseline, stays honest on all 20 tasks. Earlier community reports of reward hacking on Claude models are resolved in recent releases.

---

If you have any questions or would like to request other tests, please feel free to let me know.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/coding-or-cheating-an-investigation-of-frontier-coding-llms/191752)
