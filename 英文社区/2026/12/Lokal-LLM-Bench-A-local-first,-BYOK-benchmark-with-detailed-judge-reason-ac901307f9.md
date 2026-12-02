---
title: "Lokal LLM Bench: A local-first, BYOK benchmark with detailed judge reasoning"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-12-03T04:28:26+08:00"
link: "https://discuss.huggingface.co/t/lokal-llm-bench-a-local-first-byok-benchmark-with-detailed-judge-reasoning/193030"
tags: ["Lokal LLM Bench", "本地评测", "BYOK"]
---

# Lokal LLM Bench: A local-first, BYOK benchmark with detailed judge reasoning

开发者发布本地优先的LLM评测套件，含132个任务、自带密钥与裁判推理日志。

[阅读原文](https://discuss.huggingface.co/t/lokal-llm-bench-a-local-first-byok-benchmark-with-detailed-judge-reasoning/193030)

## 内容

Hi everyone,

I’ve been working on a new LLM benchmark and wanted to share it with the community.

**The problem:** Evaluating LLMs locally is often a pain. Many benchmarks are black boxes (you just get a score), rely on expensive cloud APIs, or don’t give you any insight into *why* a model failed.

**The solution:** I built **Lokal LLM Bench** – a fully local-first benchmark suite. It consists of 132 tasks across 8 categories (Coding, Math, Reasoning, Language, Instruction, Knowledge, Creative, Robustness).

It’s packaged as a complete Docker container (runner, tasks, scoring, and web UI in one).

**Key features:**

* **BYOK (Bring Your Own Key):** Connect it via OpenRouter or a local server (vLLM, Ollama, etc.).
* **Hybrid Scoring:** Choose between Basic (deterministic), Judge (LLM-as-a-judge), or a mix of both.
* **Detailed Traceability:** You don’t just get a score. You get a “Result Matrix” per category and a full judge reasoning log for every single task.
* **Hardware Metrics:** Tracks token efficiency and hardware metrics alongside the score.
* **Hugging Face Dataset:** The raw tasks are also available as a dataset with an `eval.yaml` for Inspect AI.

**How to try it:**  
It’s available on Docker Hub. You can spin it up in seconds:  
docker pull maximus1a/lokal-llm-bench:latest

# Or build locally from source: docker compose up -d --build

Once running, the Web UI will be available locally.

**Links:**

* ![:hugs:](https://emoji.discourse-cdn.com/apple/hugs.png?v=16 ":hugs:") Hugging Face Dataset: [Maximus1a/llm-bench · Datasets at Hugging Face](https://huggingface.co/datasets/Maximus1a/llm-bench)
* ![:spouting_whale:](https://emoji.discourse-cdn.com/apple/spouting_whale.png?v=16 ":spouting_whale:") Docker Hub: [maximus1a/lokal-llm-bench - Docker Image](https://hub.docker.com/r/maximus1a/lokal-llm-bench)

I would love for you to try it out, especially if you are running local models and want to see how they perform on tasks that actually require reasoning and instruction following, rather than just MMLU-style memorization.

I’m here to answer any questions about the architecture, the scoring logic (Node.js-based), or the dataset. Feedback and constructive criticism are highly appreciated!

[![resultsbrowser](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/4/f/4f710126a4aecaa89fb51fc0126d57c5c23059d6_2_690x296.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/4/f/4f710126a4aecaa89fb51fc0126d57c5c23059d6.png "resultsbrowser")

[![results](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/0/80610b04c940ce58e417e8c370b42772d3f3a56e.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/0/80610b04c940ce58e417e8c370b42772d3f3a56e.png "results")

[![params](https://us1.discourse-cdn.com/hellohellohello/original/3X/a/8/a8f8cfced1c7efe15c24e1be8b1617293db0655b.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/a/8/a8f8cfced1c7efe15c24e1be8b1617293db0655b.png "params")

[![judging](https://us1.discourse-cdn.com/hellohellohello/original/3X/7/6/76b9144cb3a4e565e04f35ddc4b678e4ca7a8310.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/7/6/76b9144cb3a4e565e04f35ddc4b678e4ca7a8310.png "judging")

[![connections](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/8/b/8b29ad0769bbba5dcfab3a27dbc4c2d096fb2ef9_2_156x499.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/b/8b29ad0769bbba5dcfab3a27dbc4c2d096fb2ef9.png "connections")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/lokal-llm-bench-a-local-first-byok-benchmark-with-detailed-judge-reasoning/193030)
