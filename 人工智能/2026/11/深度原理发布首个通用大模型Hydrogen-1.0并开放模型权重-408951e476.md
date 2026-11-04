---
title: "深度原理发布首个通用大模型Hydrogen-1.0并开放模型权重"
source: "魔搭ModelScope社区"
category: "人工智能"
score: 82
published: "2026-11-04T20:18:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515357&idx=1&sn=574eac76ef202315bd26c1a2d3dba17d"
tags: ["Hydrogen-1.0", "753B参数", "科研大模型"]
---

# 深度原理发布首个通用大模型Hydrogen-1.0并开放模型权重

深度原理开源7530亿参数科研大模型Hydrogen-1.0，基于GLM-5.3全参后训练，FSR评测成功率38.3%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515357&idx=1&sn=574eac76ef202315bd26c1a2d3dba17d)

## 内容

魔搭ModelScope社区 2026-11-04 20:18 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea1f8bbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSQfn1CHT5KUpb57m5e39OET6GgPwc6HlKqHnFztUaWB2OibwmfHXiafISTLaBRa40KxrUyYv6iaxuDDeczsH1qCKsL7jKbhkMa9k%2F0%3Fwx_fmt%3Djpeg)

深度原理开源7530亿参数科研大模型Hydrogen-1.0，基于GLM-5.3全参后训练，专攻化学、材料与生命科学领域的复杂研究任务。

近日，深度原理发布了面向科研任务的大模型Hydrogen-1.0，并开放模型权重。据团队介绍，该模型基于GLM-5.3，总参数量约为753B，通过全参后训练引入化学、材料科学与生命科学知识，以及实验记录和多轮研究过程数据。  
科研任务中的判断往往需要结合具体条件。例如，分子模拟得出异常的材料密度后，研究者需要判断问题来自哪里，再决定下一步如何处理。这类判断非常依赖专业知识和研究经验。  
深度原理将这类经验的总结纳入模型训练。团队使用的自有科学数据，比如实验室记录和多轮材料探索过程，让使用模型的研究者了解如何适时调整方案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a14fb49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQcvuaJaXpvM1oMqM1ZZOQ9uWguztUtuVu56z1Y3HOS1KVSnaYN0bzqOBMcYgJkdmNkJ4S4iav9AtVp7DiacwUezbBibh57deOx6Y%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Hydrogen-1.0发布图

**01**

**利用研究过程数据开展全参后训练**

科学知识可以为研究提供依据，但具体怎么做，还要看任务条件。比如，一个计算结果看起来合理，背后的假设却未必适用于当前实验，因此不能只看结果，还需要检查计算过程。  
实验方案也受设备和操作条件限制。研究者为什么选择某种方法，又为什么中途调整，这些细节在最终发表的论文中往往没有完整记录。仅凭最终结果，很难还原当时的判断，也不足以为排查异常、调整方向提供参考。  
深度原理将研究过程记录纳入训练，希望模型学到研究者如何分析结果、决定下一步行动。据团队介绍，Hydrogen-1.0 在 GLM-5.3 上进行了全参数后训练，训练内容覆盖化学、材料科学和生命科学，并加入了自有科学数据及科研人员反馈。  
数据不仅记录实验的完整过程，也包含研究者调整方案时的考虑。其中，材料研发数据保留了连续多轮的推荐与评估记录，可以看到前一轮的反馈如何影响下一轮选择。训练时，模型先学习任务范例，再根据反馈进行优化。  
考虑到科研任务的推理过程通常较长，团队调整了长文本训练方式，以保留更完整的推理记录。团队还介绍，强化学习阶段可以保存尚未完成的生成进度，后续接着生成，减少重复计算。

**02**

**公开基准评测成绩**

FSR 用于评估模型解决物理、化学和生物领域中陌生、多步骤研究问题的能力。在团队公布的本次FSR评测中，Hydrogen-1.0 的解题成功率为 38.3%，GPT-6-Astra 为 33.3%；Hydrogen-1.0 较基础模型 GLM-5.3 提高 13.9 个百分点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0c8abf7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRp9gXEsWV9s6vXbP6DTKdibCoUr5icicxERtrCAXb6Mxcsx98XqeDyHTribhT5Bic9erebSwteICYtEibXXDpj1pIVZcNZzcJibtW51Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 1  FrontierScience Research 评测。纵轴为解题成功率，横轴为每道题的平均输出 API 成本（美元）。Hydrogen-1.0 为 38.3%，GPT-6-Astra 的 max 为 33.3%。

GPQA Diamond 采用专家编写的高难度科学选择题。在团队公布的结果中，Hydrogen-1.0 的准确率为 93.0%，Kimi-K3 为 93.5%；图中 GPT-6-Astra 所列推理设置下的准确率均高于 Hydrogen-1.0。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61c3b0e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSib6RXxhglUYxjaxGhqlDCA77qCUEW7jhjnV6via3vnA0LZbDMhujPdkbgSbATNanibRqt4mQ1DPVH9iaSeVa44rh1gLvMMexoM38%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 2  GPQA Diamond 评测。纵轴为答题准确率，横轴为每道题的平均输出 API 成本（美元）

团队还公布了科学计算、单步反应预测、核磁共振结构解析等任务的内部测试结果。不同任务中的相对表现有所差异：Hydrogen-1.0 在科学计算和单步反应预测中的平均回答得分高于图中所列 GPT-6-Astra 的结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0cbc36d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQxgia5QrNPdtBYKQUtbEsuZAsIyIjtNOynv6UCBVvkkiazL6HUpiaBKugC163A79gW2uWTUVMa4h4ibo7stQgcOS6QLGBcWpaGeJ4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3  实验设计与规划内部测试。纵轴为回答得分（满分 10 分），横轴为每道题的平均输出 API 成本（美元）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4728d308&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQdzqQiaSXIln8aL8Q9DuI8VYb7poXEJ0rM9mnGF5ClNoW0kOBicJbMhticNNYwoneDIEkINR95YiagJyyeKHNqcyTkjKRArQE66uw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 4  单步反应预测内部测试。纵轴为平均回答得分，横轴为每道题的平均 API 成本（美元）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6df63a05&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRZXb206d9ceSibUzxeJOiadEndibTBOVHyTEofZUyicvSib61B2a8J0nta9XoyZqkuia0ObEBy3KU5yprdm3Z66tHkicSzeWgcPyEmuc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 5  核磁共振结构解析内部测试。纵轴为平均回答得分，横轴为每道题的平均 API 成本（美元）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94fb0ee7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSKfIXRAuAUgiaVqQJbKxYyqftHOITOV1WD2qJ4WLnCe4Z7iakMMkv4h5d7K4Ok2SU40ev0wJl98iaNHQrTxib2qjDIsSV3F8rSAbs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 6  科学计算内部测试。纵轴为平均回答得分，横轴为每道题的平均 API 成本（美元）

在实验设计与规划测试中，团队同时比较了回答得分与平均输出API 成本。图中Hydrogen-1.0相较 Kimi-K3 得分较高，输出API成本较低。

**03**

**科学研究任务中，Hydrogen-1.0能帮助做什么？**

除了基准评测，团队还展示了若干模型与工具配合完成科研任务的案例，涉及实验过程的异常排查、反应路线分析、候选搜索和实验操作检查。  
比如，在聚乙烯材料模拟中，Hydrogen-1.0得到了异常的材料密度，随后检查程序并发现重复计算的问题。修正后，模型重新运行了模拟。展现了对异常结果进行排查和修正的能力。

在反应路线分析中，Hydrogen-1.0可以根据已有计算记录自主梳理路线步骤，分析可能的推进难点，并提出替代选择。

在金属配合物搜索任务中，各个候选模型从同一批初始候选出发，每轮只推荐一个新候选，且只能看到自己所选候选的评估结果。  
经过五轮探索，Hydrogen-1.0 找到的最佳 HOMO–LUMO 能隙的平均值为4.318 eV，GPT-6-Astra 与 Kimi-K3 分别为 3.689 eV 和 3.353 eV。  
这一结果反映了模型在同一候选范围和反馈规则下调整搜索方向的优异表现。

在一项探索能否减少钯催化剂用量的演示中，Hydrogen-1.0 生成了实验操作方案。虚拟编译环境 Lab Compile能够检出实验室不满足条件的操作，可以自动拦截不当步骤。在这一过程中，模型确保了实验流程的可执行性。

这些案例展示了模型如何利用反馈调整输出，也展示了外部工具如何对模型方案进行检查。团队通过完整的研究记录训练相关能力，提升了模型科研任务的表现。

**04**

**模型权重开放与获取方式**

不同实验室的任务、设备和操作条件存在差异，即使研究对象相同，可行方案也可能不同。深度原理希望通过开放模型权重，让更多研究者在各自的任务中评估模型，并提供反馈。  
研究者可结合本领域的问题，评估模型表现并开展针对性的改进。  
Hydrogen-1.0 模型权重已在魔搭ModelScope 发布，开发者可根据模型页面的说明下载和部署，并结合自身科研任务开展验证。据团队介绍，研究者也可在深度原理的AI Scientist产品Mira中调用该模型。  
ModelScope 模型页面：

<https://www.modelscope.cn/models/deep-principle/Hydrogen-1.0>  
Mira平台：

<https://mira.deepprinciple.com/>  
技术介绍：

<https://blog.deepprinciple.com/introducing-hydrogen-1.0/>

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://www.modelscope.cn/models/deep-principle/Hydrogen-1.0)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d90a7585&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515357%26idx%3D1%26sn%3D574eac76ef202315bd26c1a2d3dba17d)
