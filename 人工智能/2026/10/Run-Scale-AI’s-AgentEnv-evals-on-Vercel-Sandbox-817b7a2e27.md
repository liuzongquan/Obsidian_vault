---
title: "Run Scale AI’s AgentEnv evals on Vercel Sandbox"
source: "Vercel News"
category: "人工智能"
score: 70
published: "2026-10-27T03:00:00+08:00"
link: "https://vercel.com/changelog/run-scale-ais-agentenv-evals-on-vercel-sandbox"
tags: ["AgentEnv", "Scale AI", "沙箱评测"]
---

# Run Scale AI’s AgentEnv evals on Vercel Sandbox

Scale AI 的 AgentEnv 评测框架新增 Vercel 提供方，可在 Sandbox 中运行任务并评分。

[阅读原文](https://vercel.com/changelog/run-scale-ais-agentenv-evals-on-vercel-sandbox)

## 内容

[AgentEnv](https://github.com/scaleapi/agentenv-framework), Scale AI's framework for testing agents against tasks and scoring their results, now runs on [Vercel Sandbox](https://vercel.com/docs/sandbox). The Vercel provider ships in AgentEnv 0.9.1334 and later, and runs the agent and its task environment in separate Sandboxes.

Try the [AgentEnv example](https://github.com/vercel-labs/agentenv-framework/tree/vercel-demo) to run an evaluation on Vercel Sandbox and inspect the task’s score and the agent’s recorded actions. After completing the [setup guide](https://vercel.com/docs/sandbox/ecosystem/agentenv), run this command from the cloned repository. It uses your existing Vercel CLI login:

Replace `YOUR_TEAM` with your Vercel team slug and `YOUR_PROJECT` with an existing project name.

Learn more in the [Sandbox ecosystem documentation](https://vercel.com/docs/sandbox/ecosystem).

[Read more](https://vercel.com/changelog/run-scale-ais-agentenv-evals-on-vercel-sandbox)
