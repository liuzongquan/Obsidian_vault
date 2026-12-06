---
title: "斯坦福 CME 295 终讲｜Afshine 与 Shervine Amidi：多模态与决策模型之后，Coding Agent 把瓶颈留给人的判断\n\n斯坦福大学 @stanfordnlp CME 29..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 76
published: "2026-12-06T16:09:56+08:00"
link: "https://x.com/shao__meng/status/2129488497547362526"
tags: ["CME 295", "Coding Agent", "决策模型"]
---

# 斯坦福 CME 295 终讲｜Afshine 与 Shervine Amidi：多模态与决策模型之后，Coding Agent 把瓶颈留给人的判断

斯坦福大学 @stanfordnlp CME 29...

斯坦福CME 295终讲总结多模态、决策模型与Coding Agent趋势，指出瓶颈从生成转向人的判断。

[阅读原文](https://x.com/shao__meng/status/2129488497547362526)

## 内容

斯坦福 CME 295 终讲｜Afshine 与 Shervine Amidi：多模态与决策模型之后，Coding Agent 把瓶颈留给人的判断  
  
斯坦福大学 [@stanfordnlp](https://x.com/stanfordnlp) CME 295「Transformers & Large Language Models」课程第 9 讲「Trending topics」，也是最后一讲。包含了整个学期 8 讲的回顾，以及多模态、决策模型、正在发生的研究方向，和收尾的实践反思。  
  
第 9 讲讲义：  
[cme295.stanford.edu/slides/fall26-…](https://cme295.stanford.edu/slides/fall26-cme295-lecture9.pdf)  
  
# 学期怎么串起来  
  
第 9 讲前半部分用「Rewinding the quarter」把第 1–8 讲串成一条线：Transformer 与注意力，LLM 形态与 MoE、位置编码，预训练到偏好对齐与推理，强化学习，系统与推理优化，AI Agents（工具调用、MCP、记忆、Coding Agent 与 Skills），评测，再到扩散式 LLM。终讲的任务不是再讲一遍细节，更像是在问：这些积木拼起来以后，边界往哪里扩，价值还剩在哪里。  
  
# 多模态：Transformer 接到图像与图文  
  
此前主线多是文本进、文本出。第 9 讲先复习 Query / Key / Value，再说明图像同样可以当成序列：Vision Transformer（ViT，Dosovitskiy 等，2020）把图切成 patch，加上 [CLS]，走 Encoder，用分类头出标签。CLIP（Radford 等，2021）用对比学习对齐图文表征；视觉语言模型则大致两条路——复用 decoder-only，把视觉特征塞进「普通」LLM（如 Visual Instruction Tuning），或像 Flamingo 那样加 cross-attention。文本到图像一侧，PPT 点到扩散、score matching、flow matching，以及像素空间与潜空间架构，并指向同系列课程 CME 296。  
  
# 决策模型：生成之外还要会「选」  
  
任务被分成生成与决策两类：写代码、翻译、摘要偏生成；工具选择、二分类、有序打分、模型路由、偏好判断偏决策。  
  
LLM 做决策的常见做法有四条：1. 结构化输出；2. 口头置信度；3. Self-consistency；4. 从 logit 抽取类别分数。  
  
PPT 随后介绍 2026 年 TypeSafe 团队的 System One / Jev 一类「决策模型」：更快、更便宜，并输出有意义的概率；能力包括二值（Noul）、无序多选（Choice）、有序打分（Score）。对照第 2 讲的 BERT，旧方案输出空间固定、要为场景微调、校准差；新路线用更灵活的答案表述、通用训练与温度缩放等补齐。OpenAI、Gemini 等也在跟进，名字会不会固定下来仍有争议，讲者倾向「大概会留下」。  
  
# 研究前沿与 Coding Agent 的下一问  
  
研究方向里，Looped Transformers 被点名为当下热点：循环主要帮推理而非知识，倾向循环中间层做抽象处理，并出现按 token 动态循环次数的工作。此外还有神经元可解释性、让模型直接读写权重，以及用 Recursive Language Models 等缓解长上下文「大海捞针」。  
  
后半从第 6 讲的 Coding Agent 往前推：生成已经很丰裕，审查仍要人来；让评审也自动化只是缓解。热观点是「代码本身从来不是真正瓶颈」，评审重心应从「看每一行」转向「核心想法与意图」。  
  
思想实验对比 Agent 前后：理解成本被外包、提问变成「让我问问我的 Agent」，合并结果却可能变成「我们刚上线的到底是什么」。结论是：能力的价值反而上升。痛点也写得很直白，单测失灵、代码膨胀、测试总过却没信号、CI 变贵；单测应反过来引导实现与最小复现，改动要小、好懂、好回滚。Memory、自更新文档与 Skills 既省事也会漂移、携带模型偏见，上下文工程要反复回到真实需求，心态偏极简。训练边界则从改模型，扩到改 harness，再到 harness-aware training，乃至模型与 harness 共优化。收尾强调用专家意见做 hillclimbing，去校准预期、啃更难的问题，并盯住效率与投入是否匹配。

![Tweet Image](https://pbs.twimg.com/media/HY12ZTqWYAA2grs.jpg)

![meng shao](https://pbs.twimg.com/profile_images/2009826888072736772/faZAxCvC_normal.jpg)

meng shao@shao\_\_meng

斯坦福 [@stanfordnlp](https://x.com/stanfordnlp) 新课 CME 295，双胞胎兄弟 [@afshinea](https://x.com/afshinea)[@shervinea](https://x.com/shervinea) 主讲，9 讲走完 LLM 全部版图：从 Transformer 架构、注意力变体、RoPE，到 LoRA 微调、RLHF/GRPO 训练，再到 Flash Attention 推理优化、MCP 与 AI Agent、扩散语言模型。  
  
课程和知名速查表全部公开。 [x.com/i/article/2100…](https://x.com/i/article/2100019396664336384)

[🔗 View Quoted Tweet](https://x.com/shao__meng/status/2100023307487809721)

💬9🔄0❤️8👀847📊9
