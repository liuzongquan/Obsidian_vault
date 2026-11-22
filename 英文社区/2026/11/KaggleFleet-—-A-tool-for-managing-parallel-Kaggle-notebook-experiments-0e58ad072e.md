---
title: "KaggleFleet — A tool for managing parallel Kaggle notebook experiments"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-22T11:35:53+08:00"
link: "https://discuss.huggingface.co/t/kagglefleet-a-tool-for-managing-parallel-kaggle-notebook-experiments/192348"
tags: ["KaggleFleet", "Kaggle并行实验", "GPU配额"]
---

# KaggleFleet — A tool for managing parallel Kaggle notebook experiments

开发者开源KaggleFleet，统一管理多账号Kaggle notebook并行实验与GPU配额。

[阅读原文](https://discuss.huggingface.co/t/kagglefleet-a-tool-for-managing-parallel-kaggle-notebook-experiments/192348)

## 内容

Hi everyone!

I’m working on KaggleFleet, an open-source tool designed to make running Kaggle notebooks more convenient for ML researchers and research teams.

### The problem

When working on experiments with multiple co-authors, managing notebook execution across different Kaggle accounts can involve a lot of repetitive manual work.

Switching accounts, pushing notebooks, checking execution status, and collecting outputs can interrupt the research workflow.

### Why KaggleFleet?

Kaggle gives every account a free weekly GPU quota. A research group with several  
co-authors has several quotas, but using them means logging in and out of Kaggle,  
copying notebooks around, and tracking who ran what. KaggleFleet does that part for you:

* **Keep your notebooks local.** Edit in your own editor and git repo; KaggleFleet stages and pushes them as Kaggle kernels.
* **One machine, many co-author accounts.** Each Kaggle account lives in its own credential sandbox, so runs can go to different accounts at the same time without leaking into each other.
* **Push, watch, collect.** Pick an account and accelerator (T4, P100, TPU or CPU), push, follow status and logs, and download the outputs when the run finishes.
* **A web panel for the team.** Accounts, approximate GPU hours used per account this week, live job status, logs, and one-click launches.
* **Built for AI agents.** Every CLI command has `--json` output and meaningful exit codes, and [`AGENTS.md`](https://github.com/towhaEL/KaggleFleet/blob/main/AGENTS.md) documents the workflow for coding agents.
* **No runtime dependencies** besides the official `kaggle` CLI. The tool itself is pure Python standard library.

| Accounts | Jobs |
| --- | --- |
| [Accounts view](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/9/89d93391e3eb20f046fe60451f4ba467416ce436.png "Accounts view") | [Jobs view](https://us1.discourse-cdn.com/hellohellohello/original/3X/b/f/bf6f6a62ec0156713ddbe3b5aada662dc4500c09.png "Jobs view") |

### Quick start

pipx install git+https://github.com/towhaEL/KaggleFleet.git

Or

pip install kaggle-fleet

kfleet doctor  
kfleet account login --label “My Account”  
kfleet notebook list  
kfleet run push train.ipynb --watch

The project is open source under the MIT license.

Repository: [GitHub - towhaEL/KaggleFleet: Run local Jupyter notebooks on Kaggle GPUs across your research team's own accounts, from a CLI, a local web panel, or an AI agent. · GitHub](https://github.com/towhaEL/KaggleFleet)

I’m particularly interested in feedback from people working on deep learning experiments, model training, and collaborative ML research.

What features would you expect from a tool like this?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/kagglefleet-a-tool-for-managing-parallel-kaggle-notebook-experiments/192348)
