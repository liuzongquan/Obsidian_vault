---
title: "本周AI项目推荐：灵创万象、MirroS、超衍智能...RSI公司们都在干什么"
source: "硅星人Pro"
category: "人工智能"
score: 72
published: "2026-11-29T13:09:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635951&idx=1&sn=4a580b74e95c9a9248bff234f13342dc"
tags: ["RSI", "超衍智能", "ASI-Bench"]
---

# 本周AI项目推荐：灵创万象、MirroS、超衍智能...RSI公司们都在干什么

介绍RSI方向六个项目，按Data-RSI、Harness-RSI、Model-RSI三类拆解其技术路径与融资情况。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635951&idx=1&sn=4a580b74e95c9a9248bff234f13342dc)

## 内容

原创 Yoky 2026-11-29 13:09 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=613bc885&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatS4icppq8AmySmlLhtEtedwOVs6Jy3DnqFI2VGjRfCdGM1Pb642KrJEM7FiczibXg1ia8hkibib8mx96Gaj96uBh5WDdpMZnqkl3KhFU%2F0%3Fwx_fmt%3Djpeg)

关于RSI

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da5a15ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatRXdexdciavXhCWSWjOJ9astlSR1Ch3vrpgD2yjic8V4I44klchKJ1KDc4gGGgMKbXdqLHGLsowNwLdNYaV2bxiaBsrXK4h8BI0b8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者*｜*Yoky

过去几个月，RSI（递归自我改进）成了大模型创业最热的方向，短时间内跑出一批融资过亿的新公司。

剥掉概念外壳，一线团队正在走两条不同的路：**一条改框架（Harness）**，不动模型参数，通过不断修改外围的工具、记忆库和工作流，让 AI 越来越会完成任务；**另一条改模型（Model）**，把做任务乃至与物理世界交互产生的经验变成训练信号，写回模型参数，让模型本身变得更聪明。

落到每家公司目前真正做出来的产品上，它们切入的是三个具体环节：**Data-RSI** 决定模型“下一轮学什么”；**Harness-RSI** 决定 Agent“下一轮怎么做”；**Model-RSI** 解决“怎么把经验写进模型参数”。

以下是值得关注的 6 个项目。

1

**一、Data-RSI：自己找弱点出题，决定模型下一轮学什么**

普通合成数据追求数量，Data-RSI 追求“缺什么补什么”——从失败记录里找到能力短板，自动出题、解题再拿回去训练。

这里面最关键的在于判卷：一旦离开有标准答案的数学和代码，模型怎么判断自己编出来的答案是对是错？

**01 超衍智能：让模型把科研试错过程变成训练数据**

超衍智能官网｜<https://apexin.ai/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4130750d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRP9ukicI9d7xj6yqWVnlCzeagOc49S2IOTgZKLRrGnR41ZRxqpGpQjyVmzDVHECqQ6JRMGJrLziaFpRLu2VFKA3gonnia9rN9kWI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**产品概述**

超衍智能成立于 2026 年，聚焦面向 AI 科研的基础模型。它希望模型拿到一个研究想法后，自主跑完方法设计、写代码、做实验到写论文的全过程，再把中间产生的研究轨迹筛选后回流至中训练和后训练。

团队还联合高校和科研机构推出了评测集 **ASI-Bench**，专门衡量 AI 在缺少人类方法指导时，独立完成整个研究项目的能力。

**创始团队**

创始人陈勇超是清华大学人工智能学院助理教授，先后就读于中国科学技术大学及哈佛—MIT 联合培养项目，曾在 Google Research、DeepMind、Microsoft Research 和 MIT-IBM Watson AI Lab 从事研究；核心成员来自清华、北大、哈佛和 MIT 等高校。

2026 年 9 月，公司完成天使轮及天使+轮融资，累计金额近 4 亿元人民币。投资方包括 IDG 资本、星连资本、晶泰科技、德迅资本、无限基金、初心资本、云岫资本，以及中关村科学城基金、深创投和上海未来产业基金。

**为什么值得关注**

互联网公开语料里只有写好的论文，缺少“实验怎么做砸、代码怎么改对”的中间试错记录，超衍目前瞄准这块稀缺数据。

但开放科研不像刷算法题那样能立刻判对错：如果系统用现有标准找弱点，又用同一套评价器给自己打分，往往容易滑向“只挑稳妥实验刷高分”的局部循环。

它接下来需要结合晶泰科技这类产业方的真实实验来验证结果，并用未见过的任务证明：新模型面对陌生领域时，能不能用更少的数据和实验更快学会新能力。

**02 无尽前沿：两个 Agent 左右互搏，筛出一万条高难训练题**

无尽前沿 BigBang 官方页面｜<https://endlessfrontier.tech/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1b8f9f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSkj31G2s0Q2Mb7duhJepr5nxsPMJZV7spSgJIgr4RpNLya4xUf8o06q9LNskQiaDQFVpRX6NicjLxm881dgETO11IXXRXOQb3lU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**产品概述**

无尽前沿开源的 **BigBang-V1** 是一个基于 Qwen 系列后训练得到的 35B 级模型。它的核心是一套双 Agent 对抗合成数据的流程：Generator Agent 持续提出并求解高难度的理工科与技术问题，Critic Agent 再从正确性、难度、可扩展性和多样性等维度严苛筛选，同时用留出的真实研究任务校准数据分布，防止越编越偏。

团队最终构建出约 1 万条高难度后训练样本，并公开了模型权重和模型卡。

**创始团队**

无尽前沿以联合研究团队形态运作，成员包括上海交通大学人工智能学院副教授陈思衡（卡内基梅隆大学博士，曾在 Uber ATG 从事自动驾驶研究）、助理教授张林峰（长期研究模型压缩、数据蒸馏和高效训练），并与深势科技及上海高等算法研究院保持研究和工程协作。

**为什么值得关注**

相比只讲愿景的公司，无尽前沿直接交出了能被第三方下载复测的模型权重，证明靠 1 万条经过严格验证的合成难题，就能明显拉高 35B 模型的推理与编码表现。

它的局限也很清晰：目前造出来的题主要依赖程序、计算、模拟或领域工具来验真，还很难铺开到没法自动验算的场景；而且出题与审题规则依然由人工固定，这套数据引擎本身会不会随着每一轮训练变得更强，尚未得到充分证明。

1

**二、Harness-RSI：改外围工具和记忆**

不重新训练大模型，只改外面的 Prompt、工具箱、记忆和任务分配逻辑，更新最快、成本最低。

这条路的核心追问在于：框架里攒下来的究竟是换个场景依然管用的通用方法，还是只对眼前考题生效的临时补丁？

**03 灵创万象：用 9B 小模型当指挥官，调度大模型和技能库进化**

HKUDS 开源主页｜<https://github.com/HKUDS>

**产品概述**

香港大学计算与数据科学学院助理教授黄超，正带着在校园打磨数年、以 **HKUDS** 之名在 GitHub 累计拿下超 30 万 Star 的研究团队走到台前，成立新公司**灵创万象**，把整套开源技术栈装进去押注框架层的自我改进。

他们近期的开源项目显示出某种工程闭环已经成型：最底层是用约 1.1 万行代码重构的轻量运行底座 **OpenHarness**，中间是零代码生成工具与工作流的 **AutoAgent**，顶层则是 11 月刚开源的 **AgentPilot**。

团队发现大模型写代码做任务时，很容易钻进“反复修局部小 Bug”的死胡同，反而是轻量小模型更容易跳出来换新思路。因此 AgentPilot 用一个 **9B 小模型**做指挥官，靠 KL-UCB 算法和策略记忆在线学习“派活策略”，指挥外部大模型去执行；旁边的 WorkSpace 模块则按任务真实成功率，自动保留好用的技能、修订或淘汰失败的技能。

**创始团队**

创始人黄超现任香港大学计算与数据科学学院助理教授、博导，博士毕业于美国圣母大学，曾任职于腾讯 AI Lab，Google Scholar 总引用量超过 20000 次。核心班底来自其实验室长期磨合的研究者与开源核心贡献者。

**为什么值得关注**

在概念扎堆的早期赛道里，灵创万象有极高的工程交付密度，真实代码、真实的全球开发者用户。在数学竞赛（AIME）和终端操作（Terminal-Bench 2.1）的十轮连续测试里，9B 小模型确实越跑越熟练，能帮大基座模型避开死胡同，一轮轮拉高成功率。

接下来的大考在走出测试集之后。数学题和敲命令行都有明确的成功或报错信号供小模型更新策略，但开放商业任务往往缺少非黑即白的打分；此外，攒在 9B 指挥官和外部技能库里的经验，将来能不能反过来内化成基座模型自身的能力，决定了这套轻量打法的上限。

1

**三、Model-RSI：把实践和物理交互写回参数**

只在模型外面打补丁，终归受限于基座模型本身。一些 Model-RSI 公司想把验证过的经验直接写进模型参数里。

这条路门槛最高，怎么低成本改权重、怎么防止学了新的忘了旧的、怎么应对充满意外的真实物理世界，都不简单。

**04 无涯智远：不用重新微调，算一次前向就把新知识写进参数**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7ebdad9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQyvJNxN8Jtk7FWQSGj6tUtE0S6jXsRUGqaSerm8oxZYHl9KkicGg23NGt065gQOt3IDOLSjrgzWbuDnRRtWfydhoZDicnflRUOY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**产品概述**

无涯智远于 2026 年 6 月在北京成立，方向是大模型持续学习与实时参数更新。

其代表技术 **SHINE** 是一种上下文超网络：输入一段新文本，不需要跑漫长的反向传播与常规微调，只要**一次前向计算**，就能直接生成对应的 LoRA Adapter 参数，把上下文知识快速转化成模型内部参数记住的知识。

**创始团队**

工商资料显示公司董事长为王力冉；SHINE 论文作者包括 Yewei Liu、Xiyuan Wang、Yansheng Mao、Yoav Gelbery、Haggai Maron 和 Muhan Zhang。2026 年 9 月，公司完成天使轮融资，投资方包括红杉中国、联想之星和中关村科学城等，具体金额未披露。

**为什么值得关注**

想让模型记住新经验，常规微调太慢太贵，全塞进上下文窗口又费算力。SHINE 修了一条把新文本秒变局部模型参数的捷径，让高频、低成本的模型在线更新在工程上变得可行。

但“快速生成参数”目前更像高效适配，还不等于递归进化：连续生成几十组 LoRA 参数叠在一起，会不会互相干扰、把老本事忘光？除了记住事实文本，这套超网络能不能把复杂的推理方法也写进参数，且超网络本身能否跟着多轮经验一起升级，还有待验证。

**05 超进化智能：把模型、运行框架和评价器绑在一起训练**

**产品概述**

超进化智能定位为 RSI 研究基础模型公司。它希望模型进入陌生专业领域后，能自己提出问题、形成假设、设计方案并自主验证，再把摸索出来的有效研究能力通过训练写回模型参数。

在架构上，公司提出 Model（模型）、Harness（运行框架）与 Evaluator（评价器）三端一起训练。

**创始团队**

创始人陈恺本科毕业于清华大学，博士毕业于香港中文大学 MMLab，曾任商汤科技研究总监、上海人工智能实验室大模型中心负责人，主导过书生系列大模型、科学多模态模型和 OpenCompass 评测体系；核心成员来自上海 AI Lab 及头部科技公司。

2026 年 10 月，公司完成数亿元人民币天使轮融资，由蓝驰创投领投，商汤国香资本、联想之星、英诺基金和水木清华校友种子基金等联合投资。

**为什么值得关注**

国内同时做过大规模基座训练、科学多模态模型和全套评测体系的团队不多，陈恺团队的履历显得与这条路比较匹配。

但把模型、框架和充当裁判的评价器同时放开训练，工程上极易失稳——一旦 Evaluator 跟着模型同步改写，系统很容易陷入“自己给自己放水打高分”的内耗。公司目前尚未公开可体验的模型或跨代实验数据，这张蓝图最终要靠未见领域里的跨代学习效率来兑现。

**06 MirroS（无限镜元）：把物理世界的意外，变成代码仿真考场**

MirroS 官方研究页｜<https://mirros.ai/research/building-physical-rsi-beyond-the-known-world>

**产品概述**

前面几家更多还是纯数字空间，MirroS（无限镜元）切入开放物理世界，提出 **Physical RSI**。团队认为，智能体在现实里总会遇到没见过的突发意外（比如机器狗的腿突然被电线缠住），光改动作模型没用，必须先有一个能准确模拟现实规律的世界模型。

成立短短几个月，团队连续开源了用可执行代码表征物理场景与交互规律的 **Code as Worlds**、将代码物理仿真与实时神经渲染结合的交互训练环境 **AgentGarten**，以及评测框架 **HarnessEval-W**。

当智能体在现实中受挫，系统会先诊断原因：如果是没见过这种环境突发状况，世界模型就用代码把这次意外抽象出来，批量生成同类虚拟考场；如果是动作技能没练好，智能体就在新造出来的考场里强化训练，学会后再写回模型参数。

**创始团队**

创始人兼 CEO 刘芳甫为清华大学电子工程系直博生，曾在英伟达空间智能实验室从事研究；联合创始人兼 CRO 吴佳龙为清华大学软件学院（THUML）博士生，曾在字节跳动 Seed 团队研究多模态世界模型。核心成员来自清北及英伟达、字节、腾讯、快手等团队。

2026 年 7 月，公司完成天使轮融资，投资方包括红杉中国、蓝驰创投、星连资本、无限基金 SEE Fund 等。

**为什么值得关注**

现在很多视频生成式的“世界模型”画面逼真，但物理规律经常出错，没法直接用来训练智能体。MirroS 用“可执行代码 + 实时神经渲染”做世界模型底座，既保证了物理规律可计算、可验证，又能靠大模型写代码快速造出新环境。

不过，挑战也很大，最难跨过的是虚拟到现实的落差（Sim-to-Real）。刚体碰撞很容易写成代码，但软布料变形、地面打滑、传感器噪声等复杂物理细节很难用代码无损还原，一旦代码世界和真实物理出现偏差，世界模型怎么在线自动修正而不破坏原有物理常识，决定了这条路线能不能真正落地物理终端。

RSI作为一个热门概念，事实上今天还没有谁做出了能全自动无限升级的“永动机”。大家都在各自的单点切口上啃具体的工程硬骨头。这里也存在着很大的讨论与纠偏空间。

12 月 2 日下午，我们也邀请了两家RSI的代表公司，以及一线从业者和研究员来做闭门交流。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da90d337&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FgdEn3pxzatQDsIH5ssSt3HH7NxS6b0k17euYLn8z1r41lDKgUNjR4JFPLwvAo2JERJJtPto1VDFq94iaoT0s9evHj4qR612lOhlzRxdich9Ng%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

欢迎带着问题、成果和思考来加入讨论。我们也会持续关注RSI的进展和有意思的创业公司。

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635951&idx=1&sn=4a580b74e95c9a9248bff234f13342dc)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cda3235&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQpZNMp85ZTQyLpbDYMYyyUlU9EDYfhS0Ts4WIAdPnMIV1bhCO1DYiaicDorELLWRBH4Z0mYBmMtiaWRibS5A6VpzCmEXicRtyOSFNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=1&sn=702aef38829fece86bdbdaeb2afd0318&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=520c293b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSA8W52SW84PRpJru2I9uzZl0evejsQoP4XVud4ibicp05xMDlbKbFOK6aoPRfcuDzCwhMcqt4BIFfPaNVyS0Vbic6uxGz7n9WU2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=2&sn=ad03e238fe7692931c2ef36e96b8194a&scene=21#wechat_redirect)

点个**“爱心”**，再走吧**

[阅读原文](https://www.pingwest.com/a/320009?preview=Ypmwh7q1Z1mRjYWFhamlpYmdhYQO0O0OO0O0O)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4b161a0e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247635951%26idx%3D1%26sn%3D4a580b74e95c9a9248bff234f13342dc)
