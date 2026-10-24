---
title: "对 Kimi K3.1 Pro 的真实评价。"
source: "AI产品阿颖"
category: "人工智能"
score: 85
published: "2026-10-24T14:38:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247587811&idx=1&sn=4dd93b003b58ee482587ffdb034ccab2"
tags: ["Kimi K3.1 Pro", "后训练", "3T参数"]
---

# 对 Kimi K3.1 Pro 的真实评价。

KOL实测Kimi K3.1 Pro，认为其大幅加码后训练，编程与专业任务能力接近Opus 5.5，价格为后者50%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg5Mjc3MjIyMA==&mid=2247587811&idx=1&sn=4dd93b003b58ee482587ffdb034ccab2)

## 内容

原创 阿颖 2026-10-24 14:38 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cb34449&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBmeLOf0A6lB1neEfqt6vpicfTwKnd2uiayHA0SKBTFjoSndyVJuTeKbHQHQweNxVDUpZkk4X5hEzn8TSvNTkJmj6VIKQ5Bb5WTtU%2F0%3Fwx_fmt%3Djpeg)

Kimi K3.1 Pro 发布了，这绝对不是小版本的迭代。因为它是在 K3 的基础上做的后训练，所以版本号是 3.1。

但实际体验下来，我没觉得它的智能水准比 GPT 6 Astra 弱多少。**价格的话，是 Opus 5.5 的 50%。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b689619&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiagroyM7YaBlrsDD2uGODSYMKI8sUPibKYokLEWn8hIKBNP8WevktK0cMuT4G4YyyBBIU407IAEuj3O2hHGwCOwa60p39K5gPgiacnR4FyCdQU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

早上八点多起来，看到官方的 Release Blog 已经有 5000 多转发。我在想，这背后应该也有国内用户的委屈情绪在里面。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a8cafda&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FiagroyM7YaBn0eF7srcviaRgphbTRYVfFAcAEqpCA76MWV8jol8nUSzx6CwNCASXeTHfLPwasYPZZJO5JgrfNMbLItQZKiaNicYKllWdic0DDUEs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

因为这段时间国模的进展确实又慢了下来。

Opus 5.5 在 3D、视频方面的能力确实牛 X，但这公司的缺点大家也都知道，除了贵、爱封国内的账号之外，还时不时的阴阳一下国内模型靠蒸馏它们来提升智能的荒诞观点。

**到现在，我对 Anthropic 这家公司的判断是：他们的实力确实很强，但与此同时，这公司也会故意使坏国内模型。**

所以看到 K3.1 Pro 发布，我也有点较劲的感觉。心想你看，Dario，我们的国产模型同样能做出接近 Opus 5.5 水准的东西。这次总不能又说是蒸馏了吧？

小样。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c8a4b12&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FiagroyM7YaBmpMAPv43qUqiaHPIOOq9IjcOHYJSylp3n2HPiaWucZicrUjkV72Y47tAXtXVH3LLk9FLpK745Mx0jgDZpSteQ1XaEOzrjueQ3reU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

******#01******

**发力后训练**

7 月，Kimi K3 发布时，最引人关注的特性之一，就是它接近 3T 的参数规模。这在当时的开源模型中，已经是非常惊人的水平了。

**我那会儿还专门写过，国内有能力训练这种规模模型的公司，掰着指头数，恐怕也就那么两三家。**

从模型训练的角度来看，目前大模型能力的提升，大体有两个方向。

1）预训练，包括扩大模型规模、优化模型架构，以及提升训练数据的规模和质量。

2）后训练，包括监督微调、强化学习等。**尤其是最近一两年，大规模强化学习已经成为提升模型推理和复杂任务处理能力的重要手段。**

这次 K3.1 Pro 则是在 K3 的基础上，大幅增加了后训练的投入。看完他们的 Release Blog，我觉得可以得出这样一个判断：

****Kimi 正在尝试通过大规模后训练，把模型在编程领域积累的能力，进一步扩展到更多可以实际执行、反复验证的专业任务中。****

后训练的竞争，可能越来越取决于模型能在多少高质量的环境里反复试错，并获得可靠的反馈。

下面这是我在 Release Blog 看到的信息。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=904f1bcd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBmLkUMvednw8Dv3xmI8NUEzCRfZ4mFgOkhBV0FR0mEgytEg6BA6NC9fw3iaLicPMs7OzicIeicRhHb3If2mXRbDribvDubhnlU6jdM0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**这些技术名词听起来比较枯燥，但实际上，都是大规模 Agent RL 非常重要的基础设施。**

举个例子。

过去我们训练模型做数学题，只要模型给出一个答案，就比较容易判断对错。**但如果要让模型学会完成一项复杂的编程任务，就需要给它提供真实的执行环境。**

让它修改代码、运行测试、发现错误，再继续修改。训练系统根据这些实际执行的结果，给出奖励并更新模型。

而且，这个过程可能需要执行很多轮。

如果想同时训练成千上万个这样的任务，就必须建立大规模的沙箱和调度系统，还要确保任务本身的质量，以及最终的评判结果足够可靠。

**所以 100% 可以确定，Kimi 在后续训练上开始发力了。**

******#02******

**K3.1 Pro 的关键能力**

除了大规模的后训练投入外， K3.1 Pro 还有几个关键点：

1）这次模型的正式名称叫 K3.1 Pro。之前 K3 就直接叫 K3，没有 Pro 这个后缀。这是不是意味着，后面可能还会有 Flash 模型？

**2）K3.1 把重点放到了 Coding、3D 创作、金融研究、网络安全等专业领域。**相比编程和 3D，**金融是 AI 重要的杀手级应用场景。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea550d12&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBk4ibFcSpJSMA60MBaPBV1cicUOLK0uZjrMs5uia4w1IicIelYn0zicyR076UL39IhU01oqibaFrdlHAFHvSOR3nXI3muaTDd3SWflw8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**因为金融行业有非常高频的 Deep Research 任务。比如财报分析、公司研究、行业比较、估值建模，这些确实需要大量资料检索、核验和推理。**

而且金融对数据的准确性的要求非常高。

比如，一份投资研究报告，即使写得很漂亮，只要里面引用了几个错误的数据，或者关键财务指标计算有问题，分析师就得重新核对，甚至可能影响最终的投资判断。

Kimi 这次专门针对事实准确性进行了优化。

**根据官方披露，在一组刻意挑选的、容易出现事实错误的内部压力测试中，K3.1 Pro 的单项事实陈述错误率，从上一代的 23.35% 降到了 8.3%。**

3）网络安全。Kimi 发现，即使没有专门以提升网络安全能力为目标，随着后训练规模不断扩大，模型的漏洞研究能力也会得到提升。网络安全和 Coding 能力确实耦合度比较高。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bea3557&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlTkiaNHAla71XSb6VHcX6HJXiaHRkdCSZicqbibia5xrd0A2vQmSab5x2at7ruQiaia6wEEOibk992ibOSQQRzGG7LrqAzz47ZibMVJ83TM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

******#03******

**真实 Case**

接下来，我分享下我们团队做的一些 Case。最想展示的，当然还是 3D 类任务，最近这个方向确实挺火的。

**因为 3D 任务很有意思，它能同时考验模型的审美、Coding 能力，以及对三维空间和物体结构的理解。**

这里我想顺嘴说两句，昨天还有同事问我，这是不是需要依赖 Computer Use，让 AI 像人一样操作专业软件？

不是。很多专业的 3D 软件，本身就支持通过代码来控制。

比如我比较熟悉的 Blender。**平时我们使用这个软件，基本上都是拿鼠标创建物体、调整形状、设置材质和灯光。**但这些操作，也可以通过 Python 脚本来完成。

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=281dfc34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlZHqwvIPdwHYicXnvHrEYE5bQWxevo2QXvKLwia7SgwibGxNxic2DFXN2fDrDXpUUnrRORdvtRYay8MmBdWibxQxAickEoENaX9cEz8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这样一来，模型只需要理解我们的需求，编写相应的 Python 脚本，再通过工具运行，就能让 Blender 自动完成三维建模、材质设置、场景搭建，甚至动画和渲染。

**所以，**这事其实非常考验模型的 Coding、空间理解和长程任务能力。****

下面开始是我同事做的一个森林漫游的场景。

大家现在看到的这段录屏，其实就是一个 HTML 网页。

**背后的技术逻辑是，Kimi K3.1 Pro 理解我的需求之后，先编写 Python 脚本，调用 Blender 完成三维建模，再把生成的 3D 模型导出，最后通过 Three.js 在网页里渲染和展示。**

![文章图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe9e6bae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBnuAkUuEIzmIZZKVLYYejSgtC9D6OW1ZsqVQAabvA9DJdmpmJdNWqThPe6v5GmcYOe3df3Ciaw9bn97IPicLDvToQUkc2v751jjI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以，你看到的都是在三维场景里实现的，而不是简单嵌入几张图片或者一段视频。

下面这个是我做的学校篮球场的 3D 效果。

这次我刻意没有让它用 Blender，咱们看看纯前端实时 3D 方案效果如何。截图是具体的技术实现，主力是 Three.js。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d671f51&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FiagroyM7YaBkiaoo2Eo4wKXn2FYnxF5dkrlRk0tauB3kdsA6rgq7TPniclWgGuhGRpC9gWXFZS9PZicwRa7j2nJrv2tZ7vUD6XJTBGibVA1qCicGQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

紧接着我又用 Blender 重新跑了一次。在 Kimi Code 里，它会直接启动多个 Agent 并行工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a10430eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlOBNMIfDroJF11LSS7P2ybTQnzb542YQUicQrPLgI1qoCWTxiby9fibQ3zJYxc1CNMcXuXPCZib8FfjQ0IAYXafZokhk5uKg3ygJw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

下面这是最终的效果。用 Blender 跑还是挺费时间的，因为它要不停地渲染、检查。而且渲染是在本地，电脑配置不好的话，会卡。Blender 这工具非常吃内存。

我还渲染了一个我们新产品谷雨的材质的物理态模拟，直接渲染出来了 MP4 视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=284537d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBmz4KEA5CvhKDrHhjMxNybRW1YSkib9hwWfNQUUyMJacVgf4ic9sRcwPJO5Fwt54qv9Uj1Yics5Yx9ILzuHwgVJvgwPvRQibQcsTKM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这是最终效果：

另外还有一个挺有意思的 Case，我们用 Kimi 做了一个涡扇发动机的 3D 拆解网页。

整个模型展示了 1577 个零件，包括风扇、压气机、燃烧室、涡轮等结构。我们还做了分层查看、局部拆解、剖切，以及气流展示模式。

这种任务其实挺考验模型能力的。毕竟，它需要理解不同部件之间的空间关系。当然，这套 3D 模型在机械结构上究竟有多准确，还需要专业人士验证。

**但从整个 3D 场景的复杂度和交互设计来看，已经非常惊艳。**

******#04******

**写在最后**

我的朋友 InfiniSynapse 创始人海林说，K3 之后，Kimi 就是当之无愧的开源之王。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4280700&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBnmqoPDLwVVeeTV9fPXUYDr7q1iaqYFYN9JIl4QiczLrlAKy3fgVxhFC5cgXur7wHdvC6auH3iaEibiaowuz3vRnKsqxR4LUG1axrsU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

无比赞同。说实话，这段时间我最心心念念的模型，就是 Kimi K3.1。

因为 Opus 5.5 实在太强了。尤其是 3D、代码生成视频这些方面，真的有点高山仰止的感觉。**甚至 GPT-6 Astra，在我体验过的一些任务中，我都觉得跟它还有不小的差距。**

这段时间，国内的 DeepSeek、小米、阶跃等公司也陆续发布了新模型。这些模型都还不错，基本功很扎实，各有各的亮点。但要说能跟 Opus 5.5 正面较量，肯定还是差点意思。

**在我心目中，真正有可能和 Opus 5.5 正面较量的国产模型，也就 Kimi 了。**

K3 已经有了接近 3T 参数的底座，推理、Coding 和审美能力也都相当不错。

我一直觉得，如果能在后训练上再往前迈一大步，Kimi 确实有机会追上这些最强的闭源模型。包括 Anthropic 之前也明确提到过，大参数模型的天花板更高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c3fd75d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBnKBDucScrMn6iaQRZ3Su0qqdeKoPkVFWsV92Zx5ib6ybgm3yrhD2l6bxMNEI5yIaAFicwBzzyemwCeiaQcgPxfAjFa5ETV9AZvFPA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所以，从 K3 发布之后，我就一直盼着 K3.1，甚至还专门找朋友打听过进展。

原本以为，7 月 K3 发布之后，一两个月应该就能等来新版本。没想到一直没有消息，后来小红书上甚至还有人传什么训练崩了，也不知道是真是假。

**就这么等了三个多月，K3.1 Pro 终于来了。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ea0219b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FiagroyM7YaBlZhTvDq9x8C9aFa70hsXqtXuicOtwzJ0eSH7MKKG1W9mdGVaCBYzg1YKZ7wiaIxprbR6wibNmRfCo8OQhUayOvGibcZJlnymxCeHs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=72a80cde&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg5Mjc3MjIyMA%3D%3D%26mid%3D2247587811%26idx%3D1%26sn%3D4dd93b003b58ee482587ffdb034ccab2)
