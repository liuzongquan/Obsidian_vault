---
title: "花200美元能换1万美元Token？都说AI公司在「赔本赚吆喝」，有人仔细算了一笔账……"
source: "CSDN"
category: "人工智能"
score: 75
published: "2026-11-19T14:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838737&idx=2&sn=6954ccf0b107130751838a759a403d47"
tags: ["Token成本", "Kimi K3", "推理成本测算"]
---

# 花200美元能换1万美元Token？都说AI公司在「赔本赚吆喝」，有人仔细算了一笔账……

作者以Kimi K3为例测算大模型Token真实推理成本，讨论Token定价是否被资本补贴。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838737&idx=2&sn=6954ccf0b107130751838a759a403d47)

## 内容

CSDN 2026-11-19 14:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4826262f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FS1iaf4GgGjEwtLzcKqxsmK3VTf6JhnsSNsMeUtnFHrmpC6rBhKjvt3BwKGl1w2eLNsaExWzCichFcbKu0Zg8cDOmaQL78Lfnialb6qctJypxHY%2F0%3Fwx_fmt%3Djpeg)

Token 的实际推理成本，可能远没有想象中那么高。

作者 | Hadley Wickham       翻译 |郑丽媛

出品 | CSDN（ID：CSDNnews）

最近，关于 AI 大模型 Token 定价的质疑越来越多。

不少人认为，现在的 AI Token 价格根本无法持续：各大 AI 公司背后都有风险投资（VC）撑腰，正在用资本不断补贴推理成本，故意把价格压得很低，先让用户养成使用习惯。等大家离不开 AI 了，再突然涨价，把此前的低价优惠统统收回去。

这种说法听起来似乎很有道理，但事实真的是这样吗？

在我看来，情况可能并没有那么夸张。不过，光凭感觉可不够，还是得拿数据说话。因此，我决定尝试算一笔账，看看 AI Token 的真实成本究竟有多高，以及如今的市场价格是否真的低得不合理。

目前，市面上已经有不少开源模型可供选择。在这篇文章中，我主要以 Kimi K3 为例。过去几个月，我一直在大量使用 Kimi K3。即使在 Opus 5.5 发布之后，我还是没有完全转向后者。坦白来讲，我确实觉得 Opus 5.5 的智能水平略胜一筹，但考虑到成本，我还是经常会选择 Kimi K3。

这背后其实涉及一个很有意思的话题：**AI 模型每次回答究竟花了多少钱？**

我打算在之后的文章中进一步讨论这个问题，因为它也与我最喜欢的 Posit Assistant 功能之一有关：成本显示（Cost Display）。这个功能可以实时展示当前对话消耗了多少 Token、花费了多少钱。长期使用下来，你就能逐渐建立起对模型成本的直观认识，知道不同任务大概需要花多少钱。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e27113a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEzzJsDM10N7TqdfLfAkzbTr2ule7Q2yRQRkvPLaZa17h4Ocu6DicTyANX6DPia4yNlQsCS1lLgxOuyto455Gp5g9OrI5RnMicW3CQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

*Posit Assistant 的聊天界面，可以实时显示当前对话的 Token 消耗量和费用。图中这次对话消耗了 3.4 万个 Token，花费 0.94 美元，使用的模型是 Kimi K3。*

所以，我认为 Kimi K3 是一个相当合适的参考对象：它可能还没有达到顶尖闭源模型的全部水平，但两者之间的差距已经不算大了。那么，用它到底需要花多少钱？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

直接调用 API：Kimi K3 的市场价格是多少？

由于 Kimi K3 是一款开放模型，用户可以通过多家服务商购买它的 API 服务，而不必自己部署模型。下面是我从 OpenRouter 整理的 Kimi K3 当前价格：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f75a0360&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExXmTezHtrICJR0LdbeKCOsxxHPv2oM8bpAdLMXcwAZN16iaecL7rerrkQuXBmgzD8EPrsHegbkfYfFdkG2N4MucxQhyT9Gc5xw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以看到，Kimi K3 的 API 服务商相当多，价格也存在一定差异。

我猜，大多数用户在选择服务商时，价格都是一个非常重要的考量因素。这也意味着，各家服务商之间存在着不小的价格竞争压力。

那么，是什么阻止了某些服务商通过资本补贴，把 Token 价格压到一个根本无法持续的水平？我认为，最便宜的几家服务商中，可能确实有一些正在使用风险投资资金补贴业务，以此吸引客户。但另一个值得注意的现象是：在价格较高的一端，有六家服务商的报价几乎完全相同。

其中一家就是 BaseTen。我们与他们合作，为 Posit AI Pass 提供模型服务。我可以亲自为他们的服务质量背书：虽然他们不是市场上最便宜的选择，但我们的合作体验一直非常不错。

当然，以上讨论的都是直接购买 Kimi K3 API 服务的价格，也就是所谓的「开箱即用」——如果不通过第三方，而是自己买硬件、自己部署模型呢？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

自己部署模型：每个月到底要烧多少钱？

我并不是本地模型部署方面的专家，因此在估算成本时，我借助了 Claude 的帮助，参考了它给出的一些硬件和运营成本数据。

在撰写这篇文章的过程中，我已尽可能逐项核对相关事实。不过，也不能排除 Claude 在某些地方给出了错误的方向，甚至存在我尚未发现的更深层问题。但不妨先来算算这笔账。

**第一步：买一台能跑得动 Kimi K3 的服务器。**

要部署 Kimi K3，首先得准备一台足够强大的计算设备。Moonshot AI（Kimi K3 的开发团队）提供了一份 vLLM 部署方案，其中建议至少使用 8 张 GB300 GPU。

有一个可选方案是 Supermicro 的 8U GPU SuperServer，而这台服务器的价格相当惊人：**55 万美元！显然，不是每个人都能随手拿出这么一大笔钱。所以，假设我们通过贷款购买这台服务器。如果贷款期限为 3 年，年利率按 8% 计算，那么每个月需要偿还的金额大约是 1.7 万美元。**

当然，还有另一种选择：直接租用 GPU。按照每张 GPU 每小时约 4 美元计算，租用 8 张 GPU 的费用，再加上后续的托管成本，最终支出与贷款购买服务器的方案大致相当。

两种方式各有优劣：

* **贷款购买：** 三年后，服务器仍然属于自己，还可以考虑出售。作者估计，到时候或许还能卖出约 15 万美元。
* **直接租赁：** 不需要承担一次性购置硬件的巨大压力，而且想停止使用时，随时可以取消。

**第二步：给服务器找个地方安家。**

买好服务器还不算完。接下来，你还需要给它找一个合适的运行环境。

这类服务通常叫作服务器托管（Server Colocation），也就是把自己的服务器放进专业数据中心，由数据中心提供机柜、网络、电力和散热等基础设施。虽然这类服务的具体报价通常很难直接在网上查到，但 Claude 给出的估算是：

* 服务器托管费用：每月约 3750 美元；
* 网络带宽费用：每月约 600 美元；
* 电力费用：每月约 700 美元。

有人可能会想：既然是自己的服务器，为什么不直接放在家里？问题在于，这种级别的 GPU 服务器会产生惊人的热量。如果真的放在家里运行，你还得专门购买一套独立空调设备来散热，显然不是一个合适的选择。

除此之外，还有一些零零碎碎的开支需要考虑。把硬件贷款、托管、电力、带宽等费用全部加起来，我估算，**自己部署 Kimi K3 的每月总成本大约为 2.3 万美元 —— 那么，花掉这 2.3 万美元，一个月究竟能处理多少 Token？**

**第三步：算算每个月能处理多少 Token。**

根据 SemiAnalysis 的估算，单张 GPU 每秒可以处理约 6000 个 Token。如果使用 8 张 GPU，理论上每秒就能处理：6000 × 8 = 48000 个 Token。按照一个月约 30 天计算，相当于每个月可以处理约 1240 亿个 Token。

当然，这只是理论吞吐量。服务器不可能 24 小时始终满负荷运行，因此我进一步假设，实际利用率为 75%——对于一家 API 服务商来说，这是一个相对合理的估计。

在这个前提下，每个月 2.3 万美元的成本，摊到所有 Token 上，意味着：每百万 Token 的成本约为 0.25 美元。

还记得前面提到的综合价格吗？按照 AI 智能体编程任务的典型使用比例（20:1 的输入输出比例，以及 95% 的输入 Token 来自缓存）计算，BaseTen 等服务商的 API 综合售价约为每百万 Token 1.13 美元。

换句话说，如果服务器能够保持较高的利用率，自己部署模型的成本似乎明显低于直接向服务商购买 API 的价格。

当然，这只是一个相当粗略的估算，但至少可以帮助我们建立一个基本的成本认知。真正经营一家模型推理服务公司，通常还能通过规模效应降低成本，并且有机会与硬件供应商谈判，获得更优惠的采购价格。不过，另一方面，公司还需要支付员工工资，以及其他日常运营开支。

因此，这笔账并不能完全代表一家真实企业的利润水平，但足以说明：**Token 的实际推理成本，可能远没有想象中那么高。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

AI 公司真的在补贴 Token 吗？

经过上面这一番计算，我基本相信，目前市场上的 Token 定价，整体上还是能够比较准确地反映底层推理成本的。市场竞争确实在不断压低价格，但从硬件、托管和运营成本来看，服务商似乎仍然有机会获得相当可观的利润。

不过，这并不意味着 AI 公司没有在补贴用户。我认为，补贴确实存在，只不过它主要发生在订阅套餐上，而不是按 Token 计费的 API 服务中。

最近，SemiAnalysis 发布的一篇分析文章就提出了一个相当惊人的数据：每月支付 200 美元的订阅费用，用户实际获得的 Token 价值可能在 2000～10000 美元之间。也就是说，按照这些 Token 的常规 API 价格计算，订阅用户实际获得的模型调用额度，可能是自己支付费用的 10～50 倍。

这显然是一种相当激进的补贴策略。

不过，这类套餐通常只面向个人用户和小型企业开放。对于大型企业客户来说，情况就不一样了：他们通常需要按照实际消耗的 Token 数量付费，而不是享受这种高性价比的订阅套餐。

换句话说，普通用户可能正在享受 AI 公司提供的「低价福利」，但企业客户未必能享受到同样的待遇。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

还有一笔账没有算：训练模型的钱谁来出？

最后，还有一个非常重要的成本没有被纳入上述计算：**模型训练成本。**

训练一个顶尖大模型，可能需要花费数亿美元。相关估算甚至表明，单次训练的成本就可能达到数亿美元的量级。而本文讨论的服务器部署、GPU 租赁和 Token 推理成本，都没有把这部分钱算进去。

目前，这笔费用主要由 Moonshot AI 的投资者承担，其中也包括政府的相关资金。从这个角度来看，你完全可以认为，这同样是一种补贴。

目前这笔费用由 Moonshot AI 的投资者承担。你可以说这也是一种补贴，这确实说得通。我也希望未来能有更多国家意识到，训练开放模型本身具有一定的社会价值，并愿意直接为此提供资金支持。

我希望更多政府认识到训练开放模型是一项社会公益（相比让前沿模型完全由私营企业拥有），并决定直接资助它。毕竟，相比于让最先进的模型始终掌握在少数私营企业手中，让更多人能够使用、研究和改进开放模型，或许也是一件值得公共资金投入的事情。

那么，你怎么看？你觉得我的这个分析有说服力吗？你是否有其他证据能说明 token 到底值多少钱？

原文链接：<https://substack.hadley.nz/p/how-much-do-tokens-really-cost>

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1b07dfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QMEd7JV6oohKJ9SgkGkTiaBZrGggH6QSVG8H5WfZpfYbcGVO12h6PPfQ%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D23)

# [2026奇点智能技术大会招募志愿者：走进AI技术盛会的现场](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838649&idx=2&sn=165c06ead196ec3f075ed32a68f1f8ea&scene=21#wechat_redirect)

# [DeepSeek开源昇腾组件工程实践：算力利用率最高99.8%，从算子库走向超节点与云训推平台，4位华为专家现场拆解](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838569&idx=1&sn=33a37ef4e500f0d58aabdab09d9f2233&scene=21#wechat_redirect)

# [刚刚，Dataify 发布了 AI Web API 1.0，一手实测来了！](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838663&idx=1&sn=d95c254b6a1d49d558cd1bdfa55935ad&scene=21#wechat_redirect)

⏰ 免费报名！

11 月 21 日（本周六），2026 奇点智能技术大会特设「AI 算力平台最佳实践专场」。围绕 DeepSeek 开源昇腾基础组件、昇腾超节点、云训练 Infra、推理 PaaS、AI Coding 全栈加速等方向深度分享，完整呈现从芯片软件生态到云端训推平台的工程落地路径。

席位有限，先报先得，立即扫码报名！！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2baeef13&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FS1iaf4GgGjEycPGibw7V1FWY59jFIJa1QInDB6PepK741IT8rXtWCjF8dCsVoCgaflskjXHEiacpdY1jW6dJZJoqfkbVXIFSdnhib7W0iaAhBw9I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1e45c0ef&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247838737%26idx%3D2%26sn%3D6954ccf0b107130751838a759a403d47)
