---
title: "A guide to improve your brand safety"
source: "Google Cloud Blog"
category: "综合"
score: 73
published: "2026-12-05T01:00:00+08:00"
link: "https://cloud.google.com/blog/topics/consulting/catch-ai-brand-safety-risks/"
tags: ["品牌安全", "AI Agent", "分层采样"]
---

# A guide to improve your brand safety

Google Cloud FDE 团队总结企业级 AI Agent 品牌安全实践，包括分层防护、延迟预算与多层分层抽样监控。

[阅读原文](https://cloud.google.com/blog/topics/consulting/catch-ai-brand-safety-risks/)

## 内容

As part of Google Cloud's forward deployed engineering (FDE) team, we build and launch consumer-facing AI agents with our enterprise customers.

Across these deployments, we consistently see customers face hurdles across industries. That’s why we’ve compiled this guide to help you identify ways to get ahead of potential issues. Ultimately, it comes down to: 

* **Defining brand guidelines early:** Agree on priority risks early, not at the end of the project.
* **Acknowledging system limits:** Deterministic controls enforce explicit rules while instruction-based controls reduce failure probability. Pair guardrails with an incident response plan.
* **Accounting for latency:** Every safety layer sits on the request path, so size your classifiers and filters for traffic spikes.

### Outline what you can predict, versus what you can’t

Effective brand safety depends on multiple layers working together to address predictable threats. To be thorough, make sure you have all the right layers working together, for example:

* **Programmatic protection**: Fast, deterministic checks that catch known attacks and obvious policy violations.
* **Generative** **logic**: Custom checks for each application that handle nuance, domain-specific limits, and structured output.
* **Customizable** **controls**: Fine-tuned classifiers and human review configured for specific operational risks.

For everything you can’t predict, continuous production monitoring is essential.

### Implement multi-tier stratified sampling

At enterprise scale, reviewing every interaction isn't practical. Simple random sampling also falls short because it treats all traffic equally, leaving reviewers sorting through routine conversations while rare, damaging failures slip through.

Multi-tier stratified sampling moves production traffic into distinct tiers (strata) based on automated risk signals, and then assigns a different sampling rate to each tier. Stratified sampling routes flagged inputs to high-priority review while maintaining a baseline sample rate to catch unpredictable edge cases. Here’s a helpful table to visualize: 

|  |  |  |  |
| --- | --- | --- | --- |
| Tier | Detection method | Review rate | Purpose |
| Tier 1 (Critical) | Model Armor flags, jailbreak attempts | 100% | Review high-risk security events |
| Tier 2 (Nuanced) | "Sensitive" flags from a small classifier, low sentiment scores | 50% | Evaluate gray areas (safe but off-brand) |
| Tier 3 (Baseline) | No triggers, high-quality scores | 1–5% | Safety net for unknown weaknesses and drift |

Tier 3 is where unexpected edge cases surface.

### Find the outliers with embeddings

Random sampling alone can miss rare edge cases. To get ahead of this, map user queries into an embedding space and group them with unsupervised clustering (such as K-Means). This helps organize traffic around validated use cases, establishing baseline behavior patterns.

For each new interaction, calculate its cosine distance and local outlier factor against these baselines. Interactions exceeding three standard deviations (3σ) route directly to Tier 1 for full review.

### Establish a measurable risk threshold

Determining the required sample size for Tier 3 human review depends on target confidence levels. If p represents the minimum failure rate you want to detect and n is your sample size, the probability of catching at least one issue is:

P(finding ≥ 1) = 1 − (1 − p)ⁿ

Solving for *n* aligns risk appetite with a predictable operational review workload:

|  |  |  |
| --- | --- | --- |
| Risk appetite (p) | Reviews needed (95% confidence) | Best for |
| 0.1% | ~3,000 | High-stakes, public-facing agents |
| 0.5% | ~600 | A standard operational posture |
| 1.0% | ~300 | Moderated content environments |
| 5.0% | ~60 | Internal or low-impact chatbots |

Calculating a 95% confidence interval for the observed failure rate allows automated drift alerts to trigger if the upper bound exceeds defined thresholds.

### Finally, close the feedback loop

Effective anomaly detection requires immediate action through two primary checkpoints:

* **Pre-deployment (CI/CD):** Prompt changes and model updates are evaluated against a golden dataset using adaptive rubrics, safety and grounding rubrics, and computation-based metrics.
* **Post-deployment (online monitoring):** Production traffic monitors score sampled interactions and send alerts to Cloud Monitoring when quality or safety metrics drop.

Confirmed anomalies are added to the golden dataset, converting production incidents into regression tests for future releases.

### Get started

Passing pre-launch testing is the starting line, not the finish line. To make brand safety a continuous, measurable practice:

1. Try the [three-tier anomaly detection notebook](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/embeddings/anomaly_sampling_engine.ipynb) on GitHub. It uses Vector Search and Gemini to build brand-safe baselines, set thresholds, and send confirmed threats to human review.
2. Read the documentation on [agent evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation) and [continuous evaluation with online monitors](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-online).
3. Set up [Model Armor](https://docs.cloud.google.com/model-armor/overview) and align your program with Google's [Secure AI Framework (SAIF)](https://services.google.com/fh/files/blogs/google_secure_ai_framework_approach.pdf).
