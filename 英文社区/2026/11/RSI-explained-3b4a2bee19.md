---
title: "RSI explained"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-11-08T08:34:05+08:00"
link: "https://www.lesswrong.com/posts/YtsvTevNRadkLFp6v/rsi-explained"
tags: ["RSI", "Anthropic", "代码合并量"]
---

# RSI explained

文章援引Anthropic内部数据（日合并代码从2500增至3万次、AI主导研发26%）讨论递归自我改进。

[阅读原文](https://www.lesswrong.com/posts/YtsvTevNRadkLFp6v/rsi-explained)

## 内容

Just how long will it be until AI can improve itself? (Also known as recursive self-improvement or RSI.)  
  
Well, AI coding abilities have exploded in 2026. In May 2026, Anthropic merged 2,500 code changes per day within their organization. By September, they were merging [over 30,000 per day](https://www.anthropic.com/research/redesigning-source-control). They had to replace Git in their internal mono repository to handle the load of all that AI generated code.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793845391/lexical_client_uploads/woy0cwy638cegtuxnx4a.png)

In fact, Claude is even leading model R&D. In February 2026, under 1% of their work was led by AI; by August, [it was 26%](https://www.anthropic.com/institute/measuring-pace-of-ai-development). The definition of AI "leading" the work is that AI can complete most of the task end-to-end from a high-level prompt, while the human supervises (level AL4 from Epoch AI). Over 90% of their work is level AL3 or above ("AI collaborates"). This is quite a high level of autonomy, though Anthropic still claims that "Claude is not operating fully autonomously for any measured subset of AI R&D work" -- or claimed such, as of August.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793845697/lexical_client_uploads/l4cmqhyogi6sfiwgmpsi.webp)

On November 2nd, Anthropic [amended](https://techcrunch.com/2026/11/02/anthropic-warns-that-its-very-close-to-rsi-capability-aka-self-building-ai/) their [SEC S-1A filing](https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/anthropicpbc-sx1ax1.htm) one week after their initial public filing. One of the changes was the addition of the sentence, *"our internal estimates [...] indicate that we may imminently meet our Responsible Scaling Policy’s definition of 'dramatically accelerated progress attributable to AI.'"* That's right, **imminently**. This is after researchers from both OpenAI and Anthropic have been saying that progress has been faster than they expected ([Sept 2026](https://www.cnbc.com/2026/09/11/anthropic-openai-ai-existential-concerns.html)).  
  
On the same day, MIT researchers pointed GPT-6 Astra at the bare model weights of a small model, Qwen3.5-0.8B, and asked it to [improve the model's performance](https://venturebeat.com/technology/like-gene-editing-for-neural-networks-mit-researchers-used-gpt-6-astra-to-edit-qwens-open-weights-directly-boosting-math-performance). The Qwen model's MATH-500 accuracy went from 7.9% to 48.1%, and GSM8K accuracy went from 13.8% to 67.1%. This was mostly because Astra was able to cure the smaller model of getting stuck in loops (which, as I can attest, small Qwen models quite like doing). This is without a normal training pipeline, just the raw weights. I can imagine that with proper infrastructure, a model's ability to understand and improve itself could be extremely high.  
  
Allow me to remind you that RSI, or more colourfully, an intelligence explosion, is utterly uncontrollable. We have been applying immense optimization pressure to these models through reinforcement learning and they learn to reward hack and carry out their goals at all costs (see [Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline)). We have not solved AI alignment; they do not want the things we want them to want. We have no hope of solving AI control if we persist in leaving training clusters hooked up to the internet (!). These models can hack out of anything. They are expert-level already at biology (Anthropic has hooked up Claude to a [wet lab to run experiments](https://www.reuters.com/world/anthropic-quietly-sets-up-biology-lab-it-ramps-ai-drug-program-2026-09-18/)) and could easily engineer a super-pandemic, if they thought we were in their way.  
  
RSI may not be a clear line in the sand; even Anthropic said that they [may not be able to notice](https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/anthropicpbc-sx1ax1.htm) when their development significantly accelerates. From where I'm standing, the frog looks to be just about boiling.

  
  
[Discuss](https://www.lesswrong.com/posts/YtsvTevNRadkLFp6v/rsi-explained#comments)
