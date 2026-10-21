---
title: "The Window Is in the Reasoning: When LLM Agents Decide to Follow Prompt Injections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24048"
tags: ["提示注入", "Agent安全", "推理过程"]
---

# The Window Is in the Reasoning: When LLM Agents Decide to Follow Prompt Injections

论文用分支 rollout 分解 Agent 遭提示注入的结果方差，发现开启思考后读取时刻固定比例从 0.91 降至 0.62，且单次运行标签与重跑最多 35% 不一致。

[阅读原文](https://arxiv.org/abs/2610.24048)

## 内容

arXiv:2610.24048v1 Announce Type: new
Abstract: LLM agents that read untrusted content can be hijacked by prompt injections. Runtime monitors that try to catch a hijack before the agent acts, and benchmarks that score each task with a single run, share an assumption: whether an agent follows an injection is settled when the injection is read. We test this assumption with branching rollouts that replay an episode exactly up to the step at which the agent reads an injection and then resample the rest of the episode many times, splitting the outcome variance into a part fixed at read time and a part decided afterwards. Across four AgentDojo suites, a Qwen3 agent without thinking is largely decided at read time (0.91 of the outcome variance lies between states); with thinking on, this share drops to 0.62 (95% CI of the drop [-0.38, -0.22]), in the same direction for three attack templates and two success labels. How much is fixed at read time is a property of the model that the same measurement reveals, and thinking lowers the attack success rate of Qwen3 but raises it for two other models. Resampling from reasoning prefixes shows that the decision forms gradually as the agent reasons. Zero-shot chain-of-thought monitors built on cheaper models miss much of what is already decided, whereas stronger monitors, and a lookahead monitor that judges simulated next actions, come close to what the prefix determines. Finally, single-run labels of thinking agents disagree with a rerun up to 35% of the time, so benchmarks need repeated runs per task.
