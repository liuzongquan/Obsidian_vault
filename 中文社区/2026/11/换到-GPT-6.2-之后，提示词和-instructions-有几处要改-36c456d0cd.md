---
title: "换到 GPT-6.2 之后，提示词和 instructions 有几处要改"
source: "V2EX · OpenAI"
category: "中文社区"
score: 75
published: "2026-11-23T12:33:50+08:00"
link: "https://www.v2ex.com/t/1259084#reply5"
tags: ["GPT-6.2", "Responses API", "迁移指南"]
---

# 换到 GPT-6.2 之后，提示词和 instructions 有几处要改

开发者整理GPT-6.2迁移要点：prefix edits会丢弃reasoning items、顶层instructions位置变化、移除temperature等参数、缓存配置改法。

[阅读原文](https://www.v2ex.com/t/1259084#reply5)

## 内容

刚才把官方那篇最新模型指南翻了一遍，GPT-6.2（Astra / Sol）和之前比，有几处迁移时挺容易踩的。原文在这：  
  
<https://developers.openai.com/api/docs/guides/latest-model>  
  
下面按我自己会先核对的顺序记一下，不当文档搬运。  
  
1. 前面的对话前缀别随便改。从 GPT-6.2 开始，Responses API 碰到「改了前面的历史」（他们叫 prefix edits）、某些换模型（包括降级）、或者换了 end user / organization，会把之前的 reasoning items 丢掉。丢了之后回答质量会掉，模型也可能再花一轮 token 把前面的活重做一遍。稳定的前缀尽量别动，这样也有利于 prompt cache。  
  
2. 顶层 instructions 的用法变了。GPT-6.2 会把顶层 instructions 接到 input 后面。想让一段长期有效的开发者说明还能命中缓存，就把它写成 input 里的第一条 developer 消息。顶层 instructions 只留给「这一次才需要的」说明。  
  
3. Astra 默认更短、更直接。以前系统提示里写「简洁一点」，换到 6.2 之后最好重新看一眼，别叠成过于干巴。意图不清楚时，它更愿意先提议下一步，然后等你确认；如果你希望它把长任务做完再停，提示里得写清楚：可以做合理假设、把活干完，只有范围明显变化、被卡住、有必须你拍板的决定、或要做不可逆操作时再问。  
  
4. 接口参数也有几处不兼容。工具调用请走 Responses API（Chat Completions 还能用，但工具调用不行）。迁移时把 temperature、top\_p、logprobs 这些参数去掉。原来用 none / minimal 推理强度的，官方建议改成 low，新接入可以从 medium 试。Astra 和 Sol 不支持 Flex（service\_tier: flex），长任务可以看 background mode 的两小时或八小时窗口。  
  
5. 缓存这边：从 5.5 及更早迁过来时，prompt\_cache\_retention 要改成 prompt\_cache\_options.ttl = "30m"。长期提示放到 input 开头的 developer 消息里，才比较容易命中缓存。  
  
官方文档后半有几段可以直接拿去试的提示词，分别针对写作风格、把任务做完、编码习惯和前端视觉。需要原句的话以那一页为准，这边不整段转载。  
  
有在 Responses API 上迁过 6.2 的，欢迎补充实际踩到的点。
