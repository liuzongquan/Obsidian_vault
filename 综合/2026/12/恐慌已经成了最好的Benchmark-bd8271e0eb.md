---
title: "恐慌已经成了最好的Benchmark"
source: "硅星人Pro"
category: "综合"
score: 65
published: "2026-12-01T10:52:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636031&idx=2&sn=b79c8a37f72820900acf3081954e5e95"
tags: ["Anthropic", "密码学", "CIRG"]
---

# 恐慌已经成了最好的Benchmark

评论梳理Anthropic密码学研究引发的RSA-2048传闻与CIRG成立始末，讨论危险性如何成为AI定价筹码。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636031&idx=2&sn=b79c8a37f72820900acf3081954e5e95)

## 内容

Sleepy 2026-12-01 10:52 北京

以下文章来源于：动察Beating

**动察Beating**

以人的尺度，理解技术时代。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c18b93f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FgdEn3pxzatQQxsVOpuykgdSooNZC1LXTq0CuAwr385dd0gZpPUJDNQkfOG5dP5luL0PyTwib1pD4mre67T2nmzJf8r3vQx48oE1dZmc5Mqvg%2F0%3Fwx_fmt%3Djpeg)

Anthropic 找到了一个竞争对手短时间内根本抄不走的答案

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=210d8eeb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatQDoRllDLFhCUOPN2DE0tSfkShxShxgoaFlicxz4SpQO4yCCicbeScDpCic4hkuk12XjfrPHmvNPcQfCRpok7FKMEbrVWfLmH5u2Y%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

文章转载于动察Beating

**文｜Sleepy**

冷战打了四十多年，长崎之后，再没有哪座城市挨过一颗核弹。

核威慑的妙处就在这里,按钮从头到尾不用按下去，只要所有人都相信你的手指搭在上面，该谈的条件就都谈下来了。

Anthropic 这两年显然也明白了这个道理。

比参数的年代，大家讲的是谁更大；比榜单的年代，讲的是谁分更高。到了今年，一家模型公司最能让人记住的，是它能让人有多恐慌。

过去两周，硅谷传言说某家前沿 AI 实验室攻破了 RSA-2048，也就是互联网用了几十年的那把加密锁。

没有论文，没有代码，没有一个被分解掉的 2048 位大整数，连是哪家实验室都没人点名，马斯克在 X 上给这条传闻留了一句 「我也听好几个人讲过。」

火就这么烧起来了。

11 月 28 日，21 位来自斯坦福、MIT 和约翰霍普金斯等机构的顶级密码学家，悄悄上线了一个叫 CIRG（Cryptography Incident Review Group，密码学事件审查小组）的网站。首页空空荡荡，只挂着一句「声明即将发布」。

紧接着，一份 GitHub 修改记录被翻了出来。

11 月 16 日到 17 日，MIT CSAIL 与 ZKProof.org 在 Stata Center 办了一场仅限受邀者的格密码闭门研讨会。11 月 16 日，组织者 Giacomo Fenzi 提交了一次 commit，把第二天原本空缺的半小时议程填成了「理解 Anthropic 的研究结果」。

到了 11 月 29 日，传闻满天飞的时候，他又悄悄提交了一次 commit，把那行字改成了平平无奇的「Discussion」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1193ee22&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrJVxgQkCrON5RmMGVmBwewLib6jphxMbsuesTVazdTfibUicfrunEzR4ek7GklVBERAHBXPGn4bVCmmQODwDB96EljDgWJVdetZicNNAiaIYNG64%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*修改记录截图｜图源：Github*

而参加那场 MIT 闭门会的 14 位学界组织者和演讲者，一个不落，全都出现在了 CIRG 的 21 人名单里。

这件事把两个问题一起摆到了台面上。

第一，密码学防线究竟有没有被撕开一道口子？

第二，哪怕这只是一场传闻，为什么「危险性」本身正在变成 AI 大模型最硬的定价筹码？

1

**虚惊一场**

点燃第一把火的人，是前 OpenAI 研究员、德克萨斯大学奥斯汀分校的计算机科学家 Scott Aaronson。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=631a430c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrJVxgQkCrONRGkGfbtLHcx1byiac6DSQfskF7bjDMicj89hMVecYr6ngz6QymHmchS0a5g5ISNfNTsQCxHODpo186icLibK5icTSyAxwY2tDibXSk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Scott Aaronson｜图源：Easy n*

11 月 24 日，他在博客 Shtetl-Optimized 的评论区回复读者，说听到了「很多很多传闻」，称一家或两家头部实验室可能掌握了 Factoring in P（多项式时间大整数分解算法）。第二天，他干脆发了一篇标题连写四遍「HOLY SHIT」的文章，表示根据多个可靠信源，几乎可以肯定有前沿实验室手里攥着密码学领域的重磅炸弹。

社交网络瞬间失控，开发者 Franz Bruckhoff 在 X 上列出一串预防建议，马斯克的那句评论，又把原本局限于密码学小圈子的焦虑，直接推给了全球金融市场和加密圈。

随后，Aaronson 紧急踩了刹车。

他公开降温，称「传闻终归是传闻」，末日论很可能在口口相传中走了样。MIT 密码学家、CIRG 成员 Vinod Vaikuntanathan 也出面表态，说网上的说法「有的被夸大了，有的彻头彻尾是错的」。Anthropic 安全框架团队的密码学家 Steve Weis 同样迅速切割，强调 CIRG 是独立学术组织，与 Anthropic 无关。

听上去，像是虚惊一场。

传闻之所以能在五天里席卷全网，是因为 RSA-2048 仍嵌在互联网的底层骨头里。它的安全性来自一种不对称，把两个大质数相乘，普通电脑一瞬间就能算完；反过来从乘积分解出质数，现有经典算力需要数百万年。尽管越来越多现代协议已转向椭圆曲线等算法，但浏览器里的 HTTPS 证书、服务器登录用的 SSH 密钥以及各类系统更新签名，仍有相当一部分依赖 RSA。

麻烦还不止于当下。安全圈有个说法，叫「Harvest Now, Decrypt Later」。过去十几年，各国情报机构和黑客组织截获了大量加密流量与长期归档文件。虽然具备前向保密机制的现代通信不会因单一私钥泄露而全盘暴露，但缺乏前向保密的历史流量与静态密文，一旦算法被击穿，仍面临被翻旧账的风险。

哪怕今天加密圈里有人安慰自己，比特币用的是椭圆曲线加密和 SHA-256，不受 RSA 直接波及，但是金融市场从不等所有人上完密码学导论课才开始抛售，信任一旦裂缝，踩踏永远跑在算法崩溃前面。

传闻降温了，事情就结束了吗？

事实依然摆在那里。美国国家标准与技术研究院的代表，在那场 MIT 闭门会里讨论了负责任披露；平时连联名发公开信都要斟酌半个月，包含斯坦福的 Dan Boneh、约翰霍普金斯的 Matthew Green 和 MIT 的 Yael Tauman Kalai 等 21 位密码学家，却连夜拉起了 CIRG；MIT 议程里那行「理解 Anthropic 的研究结果」，又偏偏在全网围观的 11 月 29 日被抹去了。

线索藏在闭门会的名字里，那场会叫「格密码前沿研讨会」。

过去十多年，密码学界防的一直是量子计算机。只要量子算力达到足够规模，Shor 算法就能宣判 RSA 的死刑。为了迎接那一天，NIST 和全球密码学家花了整整十年，筛选并确立了新一代后量子密码标准，而这套新体系最核心的数学底座，正是格密码。

RSA 是正在老化的旧船，格密码是人类花十年造好的救生艇。

截至目前，CIRG 尚未公布审查对象，外界并不知道它具体针对哪一项研究结果，自然也不能替这 21 位密码学家下结论，说格密码的根基已经被动摇或者「密码学不存在了」。

但仅凭一个「可能」就足够让人坐立难安，如果 AI 不等量子计算机造出来，只靠经典算力找到新的数学攻击路径，就能给后量子迁移制造变数，那就相当于洪水还没涨上来，救生艇就先被戳漏了。

1

**三次震荡**

站在传闻正中央的 Anthropic，在 2026 年已经不止一次引发全网的恐慌了。

第一次在 3 月底，Anthropic「不小心」把一份还没发布的博客草稿留在了公开可访问的数据缓存里。草稿里藏着一款代号 Claude Mythos 的前沿模型，称它的网络安全能力「遥遥领先所有其他 AI 模型」。

消息曝光次日，华尔街网安板块应声下挫。iShares 网络安全 ETF 跌了约 4.5%，CrowdStrike 跌约 7%，Palo Alto Networks 跌约 6%，Zscaler 跌约 4.5%。

4 月 7 日，Anthropic 顺势走到台前，正式推出「Project Glasswing」，亮出 Claude Mythos Preview。官方的说法很体面，说这款模型自己挖出了主流操作系统和浏览器里的数千个高危 zero-day 漏洞，其中一个在 OpenBSD 里藏了 27 年，一个在 FFmpeg 里藏了 16 年。因为「太危险」，它不能公开发布，只能由 Anthropic 牵头，向微软、谷歌、苹果等受邀巨头定向开放防御权限。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9bf1a76f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrJVxgQkCrOO4ZTQjLFLdwYP1XV9em5xWlJSFYUL3BsdeZnmm6LyV2cdDIaicTVcqXsp84f9WfCa8Ikr9Tv1ZTpE33XWhR0OkyBaic02kSlx3I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Project Glasswing 官宣｜图源：Anthropic*

4 月 9 日到 10 日，第二轮抛售席卷华尔街。Cloudflare 在 4 月 10 日单日跌近 13%，标普 500 软件与服务指数年内跌幅达 25.5%。

第二次是在 7 月和 9 月，主角换成了密码学。

7 月底，Anthropic 公布研究成果，Claude Mythos Preview 协助研究人员构造出针对 HAWK 的密钥恢复攻击。HAWK 正是 NIST 评审中的后量子格密码候选方案，研发团队随后直接撤回了标准申请；同期公布的，还有对 7 轮简化版 AES 的改进攻击。

9 月 19 日，师从 RSA 发明人之一 Ron Rivest 的 Anthropic 密码学家 Steve Weis 宣布，自己用 Claude 将开源工具 CADO-NFS 移植并优化到 GPU 上，调用公司内部最多 2048 块闲置 GPU 跑了 10 天，分解了 RSA-896。

第三次就是 11 月这次。

11 月 16 日至 17 日，MIT 闭门会讨论「理解 Anthropic 的研究结果」。

11 月 19 日，Anthropic 登陆纳斯达克，股票代码 ANT，募资超过 810 亿美元，创下史上最大 IPO。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b95308a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrJVxgQkCrOOtdiczqQUCHAticpKvPuSiaticQ6bC3sWQC5mOUr0fvnmXIbgfibE6VicOuKJbAXHDLwWnz65xEYz6XdfJR9uFLA2q2ylrwgbed9jkc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*Anthropic 敲钟｜图源：Nasdaq*

短短几天后大盘转冷，ANT 跌破 83 美元的发行价。紧跟着，RSA-2048 传闻席卷全网，21 位密码学家挂出 CIRG 招牌，MIT 的 GitHub 记录在 11 月 29 日被抹去。

看到这里，还有多少人真的相信，这一切只是纯粹的科学探索？

单独看，每一次都可以是正当的科学探索。但把它们放进同一家公司的商业化进程里就会发现，科研成果的破坏性，正在成为企业技术领先的证据。

Anthropic 的 ARR 从 2025 年底的 90 亿美元一路狂飙到 2026 年 7 月的 650 亿美元以上。就在刚刚过去的 IPO 窗口期，CEO Dario Amodei 出售股票套现约 2.8 亿美元，按上市后的股价计算，他的个人身家已超过 200 亿美元。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf9c3fe2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrJVxgQkCrOM8q0e8gIzMnqSRsKz7nuOxTXICiaSBhU3nmqlzQBG7j2m9hhYXN9iaG4VJ1OBuY4B9UejATkwS6HnYWrI6E63yuaaiauHNQGRQia0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*IPO当天，纳斯达克门外｜图源：Mike Segar／Reuters*

这家公司按发行价计算的估值约 1.5 万亿美元，上市不到一周就破了发，按流通市值算一度跌回 1.1 万亿美元上下，正急着向纳斯达克证明自己配得上史上最高定价。答对几道奥数题，华尔街给不了你 1.5 万亿美元的估值。但如果你能证明自己的模型可以挖穿 27 年没人发现的底层系统漏洞，可以逼退 NIST 候选密码标准，而围绕它的传闻发酵期间，21 位全球最顶尖的密码学家又恰好挂出了一个审查小组的招牌，故事的性质就完全变了。

跑分表不再值钱，恐慌就成了最硬的 SOTA。

Anthropic 找到了一个竞争对手短时间内根本抄不走的答案，把「文明级风险」做成自己的新 benchmark，把科研突破包装成了最锋利的公关武器。

1

**恐慌定价**

哪怕 Anthropic 对这次传闻毫不知情，为什么一家 AI 公司依然能靠外界对「危险性」的想象，拿走品牌价值、资本溢价和政策影响力？

答案要回到传统 benchmark 的失效。

过去几年，模型公司最熟悉的竞争语言是跑分。但传统 benchmark 有一个天然缺陷，只要测试公开、方法可复现，竞争对手就能刷题，很快在分数上追平甚至反超。

危险性叙事完全不同。

一家模型公司宣称某项能力过于强大、过于危险，因此不能向公众开放，外界就失去了独立复现和交叉验证的条件。更微妙的是，「不开放」本身会被市场反向解读为「它确实强到需要被锁进保险柜」的证据。

一套自我证明的闭环就此成立。不能公开验证的能力，反而因为不能公开验证，获得了比任何跑分表都更大的想象空间。

围绕这套闭环，AI 行业已经长出了一套不需要阴谋也能自动运转的商业激励机制。

只要一家前沿实验室展示出具有破坏性的技术能力，无论是 27 年未被发现的底层漏洞，还是让密码学家连夜拉群的未知进展，市场就会把「危险性」直接换算成「技术代差」，并迅速兑现为三重回报。

第一重是资本溢价。在二级市场，技术代差预期直接决定估值倍数，能击穿旧世界基础设施的能力，才配得上万亿美元的叙事。

第二重是商业溢价。安全和加密领域存在一种极端的不对称，打破一套秩序，只需要少数巨头手里的前沿模型，而修补这套秩序，却需要全球的银行、云厂商以及成千上万的企业一起行动。哪怕像「Project Glasswing」这样在初期拿出最高 1 亿美元免费额度和 400 万美元捐赠，这笔让利也改变不了结构本身。

定义威胁边界的是实验室，握着定向防御入口的也是实验室。全行业的焦虑，最终会沉淀为长期的生态依赖与企业采购需求。

第三重是监管话语权。一项技术一旦被定性为「文明级风险」，监管法案往往只能参考最先拉响警报、也最懂前沿技术的那几家公司来写。站在安全标准的起草席上，本身就是参与定义行业准入门槛的过程。

这三重回报反过来又强化了整个行业展示技术危险性的冲动。

密码学界有一条用无数次安全事故换来的铁律，叫负责任披露，发现致命弱点后，要先悄悄通知维护方，拿出经得起检验的数学证明，留足数月甚至数年的升级窗口，最后才公开。

学术界靠漫长枯燥的 peer review 确认一项突破，但在万亿美元的 AI 叙事里，注意力遵循的是某种我们可以称之为「剧透经济（teaser economy）」的逻辑，用尚未完全兑现的未来，提前变现当下的关注与预期。

于是，一场没有论文、没有边界说明的传闻，靠社交网络上的 vibe review 就能发酵整整五天。没人需要证明它已经发生了，只要所有人都在问「万一是真的怎么办」就够了。

1

**狼来了以后**

这几天市场情绪好像在慢慢平复。不少人松了口气，还好，RSA-2048 没被攻破，也许只是格密码领域的某个局部进展。

但我们认为，就算最终证明真是一场虚惊，事情也没有变好，反而更糟。

人类社会抵御技术灾难的最后一道防线，靠的是注意力和信任。把全球的金融清算、政务网络和云基础设施从旧加密标准迁移到后量子体系，是一场积年累月基建工程，没什么性感故事可讲。推着各国政府和企业董事会持续批预算的，是清醒而稳定的风险共识。

如果每一次局部的、尚未经过检验的实验进展，都会在市场放大镜下演变成人类文明级的末日预告，透支的不只是某一家公司的信用，还有整个社会面对真实危机时的警觉。

我们都知道狼来了的故事。

回看五年前的 2021 年，Dario Amodei 带着一群科学家离开 OpenAI，理由体面而坚定，他们觉得老东家太商业化了，对安全失去了敬畏，于是要建一家不一样的实验室，把安全写进基因，把公益写进公司章程。

五年过去，这群当年最警惕商业化吞噬安全的人，做成了史上最大的一场 IPO。

商业化不仅没有杀死安全，反倒把「安全」改造成了这个时代最暴利的生意。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=01b98613&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrJVxgQkCrOMMZjSamsBAjZDXEhxFYrIu4QPUF3LZyHCuPAD17LNnQicmz9ChoIFrvar52aDTdm8skSdzibYTTKXj5adeORgPxU5RAicWXiaspbk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

*CIRG 声明页｜图源：CIRG*

截至发稿，21 位全球最顶级的密码学家还在起草那份迟迟没有落地的正式声明。

据链上交易数据，ANT 的股价现在也已经走出了破发的泥潭，徘徊在 95 美元上下。

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636031&idx=2&sn=b79c8a37f72820900acf3081954e5e95)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cda3235&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQpZNMp85ZTQyLpbDYMYyyUlU9EDYfhS0Ts4WIAdPnMIV1bhCO1DYiaicDorELLWRBH4Z0mYBmMtiaWRibS5A6VpzCmEXicRtyOSFNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=1&sn=702aef38829fece86bdbdaeb2afd0318&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=520c293b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSA8W52SW84PRpJru2I9uzZl0evejsQoP4XVud4ibicp05xMDlbKbFOK6aoPRfcuDzCwhMcqt4BIFfPaNVyS0Vbic6uxGz7n9WU2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=2&sn=ad03e238fe7692931c2ef36e96b8194a&scene=21#wechat_redirect)

点个**“爱心”**，再走吧**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=bca49989&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247636031%26idx%3D2%26sn%3Db79c8a37f72820900acf3081954e5e95)
