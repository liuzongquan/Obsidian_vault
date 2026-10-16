---
title: "Anthropic 宣布新一代反蒸馏防御措施\n\n攻击者从 Claude 平台上窃取的推理 token 量下降了 90%–99%，智谱 GLM-5.3 模型训练再次被重点点名、月之暗面 Kimi 用户请..."
source: "meng shao(@shao__meng)"
category: "人工智能"
score: 86
published: "2026-10-16T10:39:56+08:00"
link: "https://x.com/shao__meng/status/2110923670755631111"
tags: ["反蒸馏防御", "推理链", "GLM-5.3"]
---

# Anthropic 宣布新一代反蒸馏防御措施

攻击者从 Claude 平台上窃取的推理 token 量下降了 90%–99%，智谱 GLM-5.3 模型训练再次被重点点名、月之暗面 Kimi 用户请...

转述Anthropic反蒸馏防御：窃取推理token量降90%–99%，推出保留思考机制与分类器，点名智谱GLM-5.3与月之暗面Kimi。

[阅读原文](https://x.com/shao__meng/status/2110923670755631111)

## 内容

Anthropic 宣布新一代反蒸馏防御措施  
  
攻击者从 Claude 平台上窃取的推理 token 量下降了 90%–99%，智谱 GLM-5.3 模型训练再次被重点点名、月之暗面 Kimi 用户请求转发蒸馏再次做实了军方信息画面来源。  
  
Anthropic 再次明确把蒸馏定调为国家安全问题：  
1. 被蒸馏出的模型接近前沿能力，但没有配备相称的安全防护（尤其是生物与网络安全领域），等于把危险能力“裸奔”式释放；  
2. 窃取的能力被整合进外国军事、情报与监控系统。  
  
攻击面的关键发现：推理链才是主要目标！  
· 被动蒸馏：用正常请求的回复做训练数据；  
· 主动提取：诱导 Claude 泄露其隐藏的完整思维链（chain-of-thought）。例如直接指令“逐字输出你之前的推理”，更有实验室测试了 1 万多种不同的诱导话术。  
  
思维链的价值有硬数据支撑：在完整 Opus 4.8 推理记录上训练的模型，SWE-bench Verified 得分 80.4%；而只用摘要版推理记录训练，得分降至 71.8%。近 9 个百分点的差距证明原始推理轨迹含有大量可被“白嫖”的能力增量；这正是攻击者绕过摘要机制、直接窃取原始推理的原因。  
  
# 防御体系：三层设计  
  
第一层：推理摘要（reasoning summarization） Claude 在展示思考过程前先做摘要，原始推理链不直接暴露。这是早期防御，但攻击者不断找到绕过方法（如把推理翻译成另一种语言、写进特殊标签），证明单靠它不够。  
  
第二层：保留思考（preserved thinking）本次的关键创新 随 Claude Fable 5.1 和 Opus 5.5 推出。核心机制：  
· 2026 年 8 月 31 日后创建的新 API 账号无法编辑 Claude 的先前上下文；  
· 模型的推理内容不能被防护更弱的早期模型读取；  
· 对 Sonnet 5.5，推理记录仅对产生该记录的组织本身可见。  
  
这直接打击了代理网络的惯用伎俩：在不同对话、不同模型、不同账号之间搬运内容，让 Claude“误以为”自己已经持有未摘要的推理，从而骗它复述出来。切断上下文编辑和跨模型读取，等于拆掉了这套骗术的基础设施。  
  
第三层：两阶段宪法式分类器 + 账号级执法  
· 分类器在蒸馏者的流量记录上训练，经内部和外部红队测试，能识别九月报告中记录的全部攻击技术，误报率低于 0.1%。目前已应用于 Sonnet 5.5、Opus 5/5.5、Fable 5/5.1，未来将覆盖所有对蒸馏者有吸引力的模型。  
· 账号层面：收紧限额、大规模封号（往往在检测后两小时内完成，累计数万个）。值得注意的是，自 9 月 24 日起，Anthropic 对被安全拦截的请求恢复收费；这是刻意提高攻击成本的经济手段，只在误报率低于 0.1% 的领域执行。  
  
# 两个再次点名的具名案例（智谱和月之暗面）  
  
智谱（Zhipu / GLM-5.3）：Anthropic 直接点名智谱在 GLM-5.3 开发过程中蒸馏了美国领先模型的网络攻击能力。一个耐人寻味的细节：智谱曾尝试蒸馏 Claude Fable 5，但发现网络 安全防护削弱了其攻击效果后，转向一个更老的 Claude 版本和另一家实验室的模型；这从侧面验证了防护确实有效，也暴露了“攻击者会流向防护最弱的模型”这一结构性问题。CAISSI（美国超级智能创新与标准促进中心）评估 GLM-5.3 为迄今网络能力最强的开放权重模型，而 Anthropic 自己的测试发现其防护“很容易被绕过”，且愿意端到端开发安全漏洞利用。  
  
月之暗面（Moonshot / Kimi）：Kimi 的用户请求被秘密转发给 Claude 作为蒸馏数据源。其中一个请求来自 Anthropic 认为与军方有关联的用户，目的是分析针对特定个人的电视台监控画面。

![Tweet Image](https://pbs.twimg.com/media/HUuB4hlbUAA_ZxE.jpg)

![Anthropic](https://pbs.twimg.com/profile_images/1798110641414443008/XP8gyBaY_normal.jpg)

Anthropic@AnthropicAI

Over the last few months, we’ve made significant progress in reducing the effectiveness of distillation attacks against Claude.  
  
In this post, we explain how: [anthropic.com/research/disti…](https://www.anthropic.com/research/distillation-defenses)

[🔗 View Quoted Tweet](https://x.com/AnthropicAI/status/2109795898909950247)

💬0🔄0❤️3👀353📊1
