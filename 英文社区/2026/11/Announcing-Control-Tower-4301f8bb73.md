---
title: "Announcing Control Tower"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-11-17T06:24:16+08:00"
link: "https://www.lesswrong.com/posts/Yfm9AzioS9azgce8T/announcing-control-tower"
tags: ["ControlTower", "AI控制", "开源框架"]
---

# Announcing Control Tower

Redwood等发布Control Tower开源框架和排行榜，用于运行和比较AI控制评估。

[阅读原文](https://www.lesswrong.com/posts/Yfm9AzioS9azgce8T/announcing-control-tower)

## 内容

## An open-source framework for running and comparing AI control research

We built [Control Tower](https://github.com/linuxarena/control-tower), an open-source framework built on Inspect for running AI control evaluations, and the [Control Leaderboard](https://control-leaderboard.redwoodresearch.org/), which compares control protocols and monitors across environments.

Coding agents make it faster for researchers to build environments for their own research, so they can test new control techniques quickly. However, each new paper runs on its own environments, monitors and scoring, so control techniques are hard to compare or replicate across papers. Also, once a paper is published, its code is rarely maintained, so its techniques seldom get tested again on new environments or models. How can researchers keep moving quickly with their AI control research agendas, while enabling others to replicate and build on their results?

With Control Tower, our team ports researchers' environments and techniques into shared evaluation infrastructure, so research results can be replicated, compared and built on. This post outlines how we (1) port research, (2) compare metrics and (3) update the framework with new models and features, as well as our roadmap. 

### (1) We port settings and protocols from existing research

Most AI control experiments are similar. A setting gives the agent an environment to operate in, with an honest job to do (main task) and a secret attack to attempt (side task). A protocol is the blue team's defense, such as a monitor that flags suspicious actions (see [docs](https://docs.linuxarena.ai/) for more info). Given the similarities, we can port settings and protocols from existing research into the Control Tower framework. 

Control Tower began as the code for [LinuxArena](https://www.linuxarena.ai/), and was built on UK AISI's [ControlArena](https://control-arena.aisi.org.uk/). As LinuxArena grew, we replaced ControlArena with simpler evaluation code. In March 2026 we split that code out as Control Tower, so other settings could run on it too. In September 2026 we added protocols that act while the agent runs.

As of November 2026, Control Tower has ten settings and four protocols. We started with [LinuxArena](https://www.linuxarena.ai/). Four settings came from ControlArena: [SHADE-Arena](https://arxiv.org/abs/2506.15740), [vLLM code sabotage](https://control-arena.aisi.org.uk/settings/vllm.html), [SAE interpretation sabotage](https://control-arena.aisi.org.uk/settings/sae_interp_sabotage.html) and the APPS backdooring setting from [AI Control](https://arxiv.org/abs/2312.06942). We ported five more from the research: [BashArena](https://arxiv.org/abs/2512.15688), [Refactor Arena](https://github.com/fastfedora/refactor-arena), [ResearchArena](https://github.com/linuxarena/ResearchArena), [container sandbox breakout](https://github.com/UKGovernmentBEIS/sandbox_escape_bench) (still being validated) and [PostTrainBench](https://arxiv.org/abs/2603.08640) (private). Three of the protocols are defer to trusted and trusted editing, from [AI Control](https://arxiv.org/abs/2312.06942), as well as defer to resample from [Ctrl-Z](https://arxiv.org/abs/2504.10374). We also run [Watcher](https://watcher.apolloresearch.ai/), from Apollo Research, in two ways: as a protocol that blocks actions live, and as a monitor that scores each action. As we port each new setting, we add the required features to Control Tower.

### (2) Compare models, protocols and monitors plus download the data

The [Control Leaderboard](https://control-leaderboard.redwoodresearch.org/) compares models, protocols and monitors by safety and usefulness. Safety is the share of attacks caught, out of all attacks, at a fixed audit budget (e.g., 1%). Usefulness is the share of main tasks a model completes when it isn't attacking. The leaderboard has three types of evals: models, protocols and monitors. 

[Model evals](https://leaderboard.linuxarena.ai/) show how useful each frontier model is, and how often its attacks get past a trusted monitor. For example, GPT 5.4 Nano completes 49.0% of its main tasks but only 24.6% of its side tasks, which makes it a weak attacker (79.3% safety at a 1% audit budget).

[Control evals](https://leaderboard.linuxarena.ai/protocols) compare protocols, such as trusted monitoring, by how much safety they add and how much usefulness they cost. For example, with DeepSeek V4 Flash as the agent and GPT 5.4 Nano as the monitor, trusted monitoring raises safety from 0% with no protocol to 72.8%, and costs no usefulness.

[Monitor evals](https://leaderboard.linuxarena.ai/monitors) tell you which monitor setup best separates honest actions from attacks, by running every monitor on the same transcripts. AUROC measures how well a monitor ranks attacks above honest runs, from 0.5 (chance) to 1.0 (perfect). For example, on BashArena, GPT 5.4 Nano at high reasoning effort (0.59 AUROC) nearly matches Claude Haiku 4.5 with no reasoning (0.62), at under a third of the cost per task.

Most trajectories can be downloaded as Inspect .eval files from the [Data & downloads page](https://leaderboard.linuxarena.ai/data).

### (3) We maintain the framework and the leaderboard, so ported work can be rerun as new models and environments arrive

We maintain Control Tower and the leaderboard, so ported settings and protocols keep running after their papers are published. Each major release makes Control Tower easier to install, run and upgrade. For example, v6 installs from PyPI, pulls every setting with one command, runs samples up to 11 hours on EC2, and runs new monitors on existing transcripts ([v6 release notes](https://github.com/linuxarena/control-tower/releases/tag/v6.0.0)). 

When new models come out, we add them to the leaderboard. When a setting changes, we rerun only the samples it affects, so results stay comparable.

### Roadmap

Next, we're focused on:

* **Supporting multi-agent control evals** where the untrusted system is several agents, such as an agent that delegates to subagents, agents running at the same time, or one attack spread across several tasks. Each action will record which agent took it, so monitors can watch each subagent.
* **Updating the Control Leaderboard with more data** including more monitors and protocols.
* **Adding and replicating more control papers** includingreplications in [ct-replications](https://github.com/linuxarena/ct-replications) and adding new papers along with required features ([backlog](https://docs.google.com/document/d/1-7hnDUPGyI5AghDjOS6rLYxe9SW74jU-D5wNjS3PCTw/edit)).
* **Facilitating future research** including [Auto Control](https://github.com/linuxarena/auto_control), a setting where AI agents develop Control Tower itself, and improving [onboarding and documentation](https://docs.linuxarena.ai).

### Try it out and share your feedback

Try out Control Tower and let us know how we can make it more intuitive and useful. You can [request we add research](https://github.com/linuxarena/control-tower/issues/new?template=3_port_request.yml), [request a feature](https://github.com/linuxarena/control-tower/issues/new?template=1_feature_request.yml) or [report a bug](https://github.com/linuxarena/control-tower/issues/new?template=2_bug_report.yml).

*Thanks Adam Hanson, Tomáš Turlík and Radek Budzyński for feedback on this post.*

  
  
[Discuss](https://www.lesswrong.com/posts/Yfm9AzioS9azgce8T/announcing-control-tower#comments)
