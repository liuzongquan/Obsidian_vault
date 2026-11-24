---
title: "国产模型扎进 AI4S 深水区，几毫秒破译尘封18年密码学悬案"
source: "AI科技评论"
category: "人工智能"
score: 86
published: "2026-11-24T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749897&idx=1&sn=b86f43390a097ba86b3605951834a5b5"
tags: ["MiniMax MIM", "密码分析", "AI4S"]
---

# 国产模型扎进 AI4S 深水区，几毫秒破译尘封18年密码学悬案

MiniMax内部模型MIM攻破多个NIST密码候选方案，在TII McEliece中恢复94个私钥，破译效率提升43400倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749897&idx=1&sn=b86f43390a097ba86b3605951834a5b5)

## 内容

原创 高允毅 2026-11-24 18:00 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=90bc2d1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafM9jEMBw4KFA0nZvmBWEVyjW3T4HlVLfxt3d9jUD6po9uFgKg9Bey2vaQXoBltibKapk2xCoUL6rOZflWoQF3hFv7Skib8iaqPbQ0%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c4678b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafPHqjYkxCibPiaePWsVjHpiciasGdFIfW3rNbKHKmXtFmVpdNibnLI72uejjibtwZ46YUIUUIBr7zGtoKxq5xuvMLSf3A1PtibZaMJMW8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

作者丨高允毅

    编辑丨岑   峰

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)****

11月20日， AI for Science 迎来了一个载入史册的日子：Anthropic 数学家联合 Claude 拿下黎曼猜想的关键突破，同一天，以复杂的数学计算著称的密码学领域，也被AI撼动。

据 MiniMax 官方展示，**其最新内部模型 MIM， 接连攻破了多个****NIST****密码****候选方案和顶会最新发表的前沿成果**。**在****TII McEliece 中直接恢复了****94****个私钥，其中 55 个为全球首次攻克。在最受关注的****破译****效率上，速度直接提升了 43400 倍。**

MiniMax 的密码分析成果不仅引发了 Anthropic 团队成员的转发与关注，更被哥伦比亚大学终身教授、国际顶尖量子密码学专家 Henry Yuen 作为前沿案例引用，写入了最新学术演讲中。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15531628&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafPNhR7UHyQPgdvHAIICAFp4HYtibr99CgVGIEXVZ9TIrHbTXVtn7F2eVPzEb1NNmXicUuicBSSgEdaqy6n9JEwkmbz7YEPmFvkWaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图注：哥伦比亚大学教授 Henry Yuen 在最新学术演讲，将 MiniMax 的 AI 密码学分析成果作为前沿案例引用，视频直达：<https://www.youtube.com/watch?v=tpTp2WVhgJU&t=558s>

密码分析被业内视为检验 AI 是否能做真正科学研究的“试金石”。因为需要从公开的数学规则里找出设计缺陷，要求模型拥有零容错的长程推理能力，还要打通从数学推导、编写代码到实验验证的完整闭环。

过去半年来，我们看到OpenAI、Anthropic 等海外头部玩家在数学、物理、生物等领域不断抛出“大结果”，而这一次，MiniMax 代表的国产模型也踏进了科研深水区。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**01**

**密码分析到底在破什么？**

现代密码学可以简单分为密码设计与密码分析，这二者就像矛和盾的关系。密码学负责“造锁”以保护信息安全，而密码分析负责“开锁”以寻找漏洞。**MiniMax 这次正是在密码分析上发力，让 AI 扮演起顶尖“开锁匠”。**

很多人会把密码分析和 “盗号”“破解密码” 混为一谈，其实根本不是一回事。

我们日常说的“破解密码”，指的是某一个具体账号的登录口令，黑客靠猜、用已经泄露的密码去试或者钓鱼诈骗来获取密码，依赖的是口令本身的“保密性”。但密码分析不一样，它研究的是数据加密背后整套数学规则。

现代加密算法的原理通常是公开的，就像把一张防盗锁的设计图纸直接摆在你面前。密码分析要做的，就是靠高超的“数学头脑”，直接从图纸里找出先天的设计缺陷，用数学思路绕过海量计算，低成本地推导出密钥，或者拉低它的安全评级。

也正是这种特性，**密码分析成了检验大模型长程推理能力的绝佳试验场**，因为它的要求非常苛刻。

首先，它难在“零容错”。在密码学里，推导过程动辄几百步。只要公式里错一个正负号，或者代码里漏了一个比特位，最后输出的就是乱码。更关键的是，这个推导不能只是纸上谈兵，必须写出代码、跑通实验，完成真正的闭环。

我们和一位参与过北京奥运网络安保的密码学专家做了探讨，他指出，一个合格的密码分析成果，要经过五道严格的检验：

首先要把“规则”写清楚，攻击者能看到多少数据、查询次数上限是多少、已知多少历史对照都要明确；在此基础上，这些猜想必须能变成数学推导和可执行算法；同时，推理是可验证的，能恢复出密钥、构造出有效伪造或找到碰撞，得到有效结果。

不仅如此，破译的计算成本也要写出来。这次攻击究竟消耗了多少时间、内存、数据规模和算力，都要已知。而且必须在常规环境下稳定复现；哪怕最终跑出了结果，还得排除干扰因素，经得住第三方复核。

所以，密码分析和普通长程任务不一样，不是“条条大路通罗马”，它更像解一道严谨的数学题，每一步推理都必须严丝合缝，最后能不能破译成功，也有客观明确的验证标准。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**02**

**半年狂飙：从 Anthropic 破局，**

**到 MiniMax 横扫**

一年前，如果你去问密码学专家“AI能不能自己破译密码？”，大概率会得到否定的答案。

当时的密码分析陷在这样的处境中，传统的数学求解器，如Z3，只懂机械计算，无法应对复杂密码结构。而 AI 虽然懂点逻辑，但数学底子差，推导很容易出“幻觉”，根本碰不了算法底层数学结构。业内对此心照不宣，想挖出原创性的漏洞，还得靠人类专家，AI 顶多打辅助。

直到今年 7 月，Anthropic 改写了这一局面。

他们给内部前沿模型 Claude Mythos Preview 搭配了代码编写、符号运算、自动验证全套工具，让它对密码算法开展 “红队测试”。结果，Claude 只用了 60 个小时，就在 NIST 后量子签名方案 HAWK 中挖出了底层的数学漏洞。

HAWK 本来是下一代加密标准的备选方案。在这之前，全球顶尖密码学家已经对它进行了两轮、长达两年多的严格审查，一直没查出毛病。漏洞曝光后，研发团队第二天就直接退出了标准评选。

与此同时，Claude 还利用自创的代数技巧，把全球主流加密标准 AES 简化测试版本的破译速度提升了 200 到 800 倍。

这是 AI 第一次在没有人类手把手引导的情况下，独立挖出算法底层的数学设计漏洞。而且，AI 产出这类复杂攻击方案的速度，已经快到人类专家来不及复核。对此，约翰霍普金斯大学密码学教授 Matthew Green 这样评价，“AI 最厉害的地方，是能把已有的数学工具翻来覆去组合试遍，排查得比人更彻底”。

但它的局限同样清晰，当时的 Claude 更像一个 “半自主的前沿科研助手”，研究方向依然需要由人类敲定。算力成本也很高，单一项成果就要约 10 万美元计算成本。

为了摸清 AI 的破译实力，苏黎世联邦理工学院、Anthropic 等机构联合搭建了密码测试题库 CryptanalysisBench，一共 191 道题目，全部取自历届密码大赛任务。

其中，Tier1 是 49 道题，都是人类早就找到破解办法的基础题，用来检验 AI 能不能复刻已有攻击；Tier2 是 142 道题，是此前没有公开可行攻击方案的高阶难题，专门测试 AI 能不能自己挖出新漏洞。

第一轮摸底测试结果出来，当时最强的模型，也只能拿下 6 到 12 道 Tier2 题目。行业普遍觉得，AI 想要独立做原创密码分析，还有很长一段路要走。

没想到，仅仅五个月后，中国团队就突破了这个上限。

**如果说 Anthropic 完成了 0 到 1 的破局，那 MiniMax 这次覆盖面更广，测试了各种类型的加密技术。**从参加过 NIST 国际标准评选的候选方案，到用于加密文件、校验数据真伪的各类前沿算法，再到 McEliece 这类专门防量子计算机破解的经典数学难题。

MIM 不光找到了算法本身的设计缺陷，还揪出了十多处官方参考代码里的漏洞，并且在 TII McEliece、HAWK 这些人类已经找到破解思路的难题上，直接把老办法大幅优化提速，真正验证了模型能不能举一反三。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**03**

**MiniMax的三阶突破，**

**重新定义 AI 密码分析能力**

MiniMax 直接选了难度更高的 Tier 2 候选方案。它们全是参加过 NIST 国际标准评选的候选方案，经历过全球顶尖密码研究者多年的公开严审，至今没人找到实用的破解办法。而且测试全程没有任何提示，只给公开论文和参考代码，全靠模型自己找漏洞。

**▎第一阶：拿下NIST“无人破解”题库，把理论攻击拉进现实**

先从悬置了 18 年的加密算法 **Waterfall-256**说起。

它属于哈希函数。哈希函数无论输入什么内容，都会生成一串固定长度的字符，就像人类的指纹一样，是独一无二的。正常来说，不同内容的哈希函数不可能重复，否则就叫“碰撞”，意味着防伪机制失效。

Waterfall-256 是 2008 年美国 NIST 国际密码标准竞赛的候选方案。它的设计逻辑特别复杂，数据进去后，要经过三组长度不同的内部序列反复交错打乱，最后再汇总输出。当时，它的设计者认为这套设计足够混乱，防线足够高。

之后 18 年里，它确实没被真正攻破过。学术界曾提出过理论上的破解思路，但需要的计算量是一个天文数字，哪怕用超级计算机也跑不完。

但 MIM 还是揪出了一处隐蔽的规律，它发现只要输入数据的改动符合某种特定模式，经过层层打乱后，差异竟然不会扩散，原本无解的复杂运算变得有迹可循。同时，模型还优化了汇总环节的抵消逻辑，不用像传统方法那样跑两遍流程才能消掉痕迹，单趟就能完成，再配合缩小排查范围的技巧，一下子把每一步的搜索量缩小了 256 倍。

结果，原本需要超算跑上万年的理论攻击，现在在一台普通电脑的 CPU 上，生成一对碰撞最快只要 3.5 毫秒，稳定版本也不到 0.05 秒。**悬置 18 年的纸面猜想，第一次变成普通电脑就能复现的现实攻击。**

如果说 Waterfall-256 考验的是模型找数学漏洞的敏锐度，那 NIST 后量子密码候选方案 **LOCKER 与 ROLLO-I**，考验的就是如何把天文级计算量大幅压下来。

作为专门对抗未来量子计算机的新一代加密算法，LOCKER 与 ROLLO-I 的防线建立在一套超大规模的复杂方程组上。如果按照常规的方法拆开求解，光是求解矩阵就高达 5.72 亿列，存下来要 42PB 内存，相当于几万块家用硬盘的总容量，现实中根本跑不通。

MIM 换一个更省力的角度来拆解方程组，借助结构自带的对称特性，算出一组解就能推导出其余多组解，省去大量重复运算。同时，在求解之前，用数学手段消去不需要参与计算的变量，减少内存占用。

优化后， 5.72 亿列的求解矩阵减少到 2240 列，内存从 42PB 减少到 58MB，这样一套普通的电脑都能运行，最终在 12 线程下，破解 LOCKER-I 只用 1.15 秒。而针对 2019 版的 ROLLO-I-128，MIM 所需内存还不到 2 MB，单核耗时仅需 5.97 秒。 

它还摸索出一套通用的破解路数，连续测试了 27 种不同配置，其中14种直接刷新了学术界纪录。

**除了挖出数学原理上的缺陷，MIM 还在这些算法的官方源代码里，揪出了十多处人类专家漏掉的致命 bug。**有时候，破解加密不一定靠穷举计算，程序员写错代码、随机数生成有漏洞，一样能让整套加密直接失效。

比如，它在 DRS 签名方案代码里抓到一处符号笔误，直接绕过校验伪造签名；发现 RQC-128 随机数泄露，很快就能还原出原始的加密内容；还在 LAC-128、KCL、LEDAkem、ISAP 等多个候选方案里，找到内存、参数配置、采样逻辑上的各类漏洞。

这些代码同样经过全球密码学界十几年的公开检查，一直没人发现问题，MIM 在研究算法原理时顺手就把它们全挑了出来。

**▎第二阶：找出顶会前沿方案的数学漏洞**

如果说前面的 NIST 候选方案是过去几年的老考题，那近年密码学顶会和国际竞赛里的优胜方案，则是当下最前沿的加密设计。这些新方案在发布前都经过了严格的数学推导，在密码学界，代表着当下密码设计的最高水准。而MIM 依然挖出了人类专家忽略的设计漏洞。

一个典型案例，来自美国国家安全局 2024 年发布的低延迟算法**ARADI**。

这是一个分组密码，它的原理是把数据切成固定大小，反复打乱好几轮变成密文，其安全性很大程度上取决于"轮数"。一般而言，轮数越多越难破解。所以，密码分析者的工作就是尽可能多打通几轮，能攻破的轮数越接近总轮数，算法越容易被攻克。

在此之前，全球研究者拼尽全力，最多只能破解 ARADI 的前 5 轮。但 MIM 从公开的算法参数里，找到了一组此前没人注意到的数学规律，直接推到了第8轮，单核最快 2.4 秒就能还原完整主密钥。同时在 9 到 12 轮上刷新了理论攻击边界纪录。

对此，资深密码学专家向我们点明关键，ARADI 至今没公布参数设计准则，暂时还没法判定它是否已经被彻底攻破。但这次测试的意义，直接暴露了它底层的数学缺陷，倒逼设计者打造更安全的方案。

**▎第三阶：提速 43400 倍，AI 破译经典数学难题**

前两阶的突破，本质都是让AI找算法设计的漏洞。但密码学还存在一批历经几十年考验、没有明显设计缺陷的经典数学难题，MiniMax 直接缩短破译时间。

以国际公认的 **TII McEliece**密钥恢复挑战赛为例。它背后的数学难题已存在近半个世纪，也是 NIST 后量子密码标准候选方案的核心基础，挑战库里大量高阶难题，此前一直无人能解。MiniMax 这次直接恢复了 94 个案例的私钥，其中 55 个为全球首次攻克。

更值得关注的是，MinMax所展现的破译速度。**此前，国际密码学顶会发表的最优纪录，解出一道题需要 9.2 小时；而 MiniMax 的模型在一台普通的 64 核服务器上，最快 1.8 秒就解完了，速度直接提升 43400 倍。**

它是怎么做到的？MIM 先从结构里挖出了隐藏的数学性质，把待求解的方程组规模最高压缩 6.59 倍；再针对现代 CPU 底层架构做深度代码优化，充分释放算力。

这要求模型既能像数学家一样思考，又能像工程师一样动手。这种综合能力，放到和 Anthropic 的横向对比里更直观。

五个月前，Anthropic 借助 96 核服务器攻破了后量子签名方案 HAWK。这一次，MiniMax 针对同一目标进行全链路优化，把破解难度进一步降低。

过去，一套复杂攻击从理论构想到实际落地，往往要经历数月甚至数年，还有更多的攻击永远停留在理论研究中。现在，AI 压缩了研究里最耗费精力的试错过程，几秒就能跑通全流程。在同样的时间里，研究者能探索更多悬而未决的难题，密码学的科研节奏正在被改变。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**04**

**密码研究的 “手工作坊” 时代，**

**或将落幕**

长期以来，密码学乃至整个基础科学的研究，都像是一门极其考验耐心的“手艺活”。

读论文、拆公式、建模型、写代码……一个复杂假说从诞生到跑通，需要研究员熬红双眼，不断试错。哪种思路是对的？什么时候能跑通？都是未知数。

现在，这种“手工作坊”式的科研节奏正在被AI改写，它可以深度参与这些执行环节，不仅帮人类省掉干脏活累活的时间，还能提出新思路，发现设计盲区。**AI 的角色，已经从 “科研辅助工具”，开始走向 “新知识的共同发现者”。**

随之改变的，是密码学领域的重新分工。研究者可以把更多精力集中在研究方向、理论审计、验证最终结果上，能覆盖科研范围更广了。

AI4S 的竞争玩家也在变化。过去几年，无论是 DeepMind 预测蛋白质结构，OpenAI 的形式化数学证明，还是 Anthropic 突破密码分析，这些冲锋科研高地的身影中，鲜有中国玩家。而 MiniMax 这次的成果，意味着国产大模型正在关注并踏入 AI4S 的深水区，也验证了国产模型的长程推理和工程落地实力。

当科研门槛大幅拉低，未来或许会涌现出越来越多的“一人科研团队”，中国的科学家也将释放出惊人的创新效率，为攻克世界科学难题做出更实质的贡献。

参考链接：<https://MiniMax.cn/blog/practical-cryptanalysis-with-MiniMaxs-latest-internal-model>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fce29ee8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafPCDnED8CYSJMDegJx4AnNhF6ib4kgfdPZiat6u9QRrsAY4leazGbmme1ibc9CTIcISGKWMMkWhicCjUkuIYzpMYA2tmtjOdr9fL74%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2c60e523&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafOXiaDialCHORBsm0R3JKe8BjVL7WRYh3JYBCc3KhyjWyhqj9ImgIUephcaMicvAHparoDp9LK82XMkOG4o1SK5iaKQpY9hUFcNq3A%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747482&idx=1&sn=0df2e805d700299e921979008aead3dd&scene=21#wechat_redirect)

[大肥鱼遇劲敌：MiniMax M3.1 Flash 拿下 Agent 任务第一，我们实测了](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747482&idx=1&sn=0df2e805d700299e921979008aead3dd&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81425de9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOaFa6Q4BYtyKEejasAslbwX9nNA7emVoUFB5JSLIU9SJ7w2fEY3HBniaq7FficpTk6qSdzIEBBvSMszarYevgHAwwtWXMVnic4w8%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247737788&idx=1&sn=5c87ff48f8fad657e48be980cde001c7&scene=21#wechat_redirect)

[MiniMax M3 实测：第一流的模型，已经对执行层动手了](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247737788&idx=1&sn=5c87ff48f8fad657e48be980cde001c7&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b13de454&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcNFA8C0uVPusibW6wG0uwrGsBm5wRQGYHfGXHyoN2u91kCPSsjKxekxiaUcRXvRhulDiafoQ1QBYh7dRSvHI0UJbg%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://www.leiphone.com/)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9fee677d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247749897%26idx%3D1%26sn%3Db86f43390a097ba86b3605951834a5b5)
