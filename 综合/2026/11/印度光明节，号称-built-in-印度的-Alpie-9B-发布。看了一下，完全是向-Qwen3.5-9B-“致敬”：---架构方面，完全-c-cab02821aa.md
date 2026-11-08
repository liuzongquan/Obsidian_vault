---
title: "印度光明节，号称 built in 印度的 Alpie 9B 发布。看了一下，完全是向 Qwen3.5-9B “致敬”：\n\n- 架构方面，完全 copy\n- 分词器方面，词表一个字没动\n- 权重结构和..."
source: "马东锡 NLP(@dongxi_nlp)"
category: "综合"
score: 73
published: "2026-11-08T22:57:28+08:00"
link: "https://x.com/dongxi_nlp/status/2119444194661945710"
tags: ["Alpie 9B", "Qwen3.5-9B", "架构抄袭"]
---

# 印度光明节，号称 built in 印度的 Alpie 9B 发布。看了一下，完全是向 Qwen3.5-9B “致敬”：

- 架构方面，完全 copy
- 分词器方面，词表一个字没动
- 权重结构和...

马东锡指出印度Alpie 9B架构、分词器与权重基本照搬Qwen3.5-9B，仅改自我认知为India。

[阅读原文](https://x.com/dongxi_nlp/status/2119444194661945710)

## 内容

印度光明节，号称 built in 印度的 Alpie 9B 发布。看了一下，完全是向 Qwen3.5-9B “致敬”：  
  
- 架构方面，完全 copy  
- 分词器方面，词表一个字没动  
- 权重结构和数值：基本逐位相同  
  
哦，唯一不同的是模型的自我认知：  
  
chat template 每轮都注入指令，问来自哪里就答 “India”。  
  
把 X 网友当傻子么？  
  
[huggingface.co/169Pi/Alpie\_se…](https://huggingface.co/169Pi/Alpie_seed/blob/main/chat_template.jinja#L3)

![Tweet Image](https://pbs.twimg.com/media/HWnGxZBWsAAgeDf.png)

![169Pi](https://pbs.twimg.com/profile_images/2118599910736166912/QG22AR38_normal.jpg)

169Pi@169Pi\_ai

This Diwali, a little more light from India's AI research community onto the global AI landscape.  
  
Introducing the latest benchmark results from Alpie Seed, our 9B multimodal reasoning model developed at [@169Pi\_ai](https://x.com/169Pi_ai) Research.  
  
We believe the next generation of AI will be shaped not only by models that scale bigger, but by the research and engineering that make smaller models increasingly capable.  
  
We put Alpie Seed through a range of demanding evaluations across reasoning, scientific knowledge, mathematics, coding and software engineering.  
  
Here are some of the results:  
  
→ 82.54% on MMLU-Pro  
→ 84.32% on GPQA Diamond  
→ 72.99% on LiveCodeBench v6  
→ 61.20% on SWE-Bench Verified  
  
The comparison highlights some interesting results.  
  
Alpie Seed records the highest GPQA Diamond score among the models shown. On MMLU-Pro, it performs competitively with larger models, while its LiveCodeBench result is within striking distance of substantially larger systems.  
  
Its SWE-Bench Verified result of 61.20% is another important milestone, reflecting its ability to work through real-world software engineering tasks. This evaluation used mini-SWE-agent without retries.  
  
Beyond benchmark accuracy, we also examined inference efficiency.  
  
In a separate profiling evaluation, Alpie Seed recorded:  
  
→ 36.66 ms time to first token  
→ 41.37 tokens/s generation speed  
→ 9,796.22 tokens/s prompt processing speed  
  
These measurements come from a separate profiling setup and should not be confused with the comparative benchmark results.  
  
What makes this work meaningful to us is the process behind it: developing a compact model through supervised fine-tuning and reinforcement learning, evaluating it across diverse tasks, and making the resulting weights accessible to the wider community.  
  
The comparison includes published results from other model developers. These evaluations were not rerun under a common harness, so differences in methodology and configuration should be considered when interpreting the numbers.  
  
Built in India. Developed for a global research and developer community.  
  
This is Alpie Seed. And this is one step in a much larger journey for 169Pi Research.  
  
Explore the model:  
  
Hugging Face: [huggingface.co/169Pi/Alpie\_se…](https://huggingface.co/169Pi/Alpie_seed)  
GGUF: [huggingface.co/169Pi/Alpie\_Se…](https://huggingface.co/169Pi/Alpie_Seed_GGUF)  
Ollama: [ollama.com/169pi/alpie-se…](https://ollama.com/169pi/alpie-seed)  
Kaggle: [kaggle.com/models/alpie/a…](https://www.kaggle.com/models/alpie/alpie-seed-9b)  
  
Happy Diwali from everyone at 169Pi.

![Tweet Image](https://pbs.twimg.com/media/HWlhX0LawAAfCjj.jpg)

[🔗 View Quoted Tweet](https://x.com/169Pi_ai/status/2119333340696428838)

💬0🔄0❤️2👀873📊1
