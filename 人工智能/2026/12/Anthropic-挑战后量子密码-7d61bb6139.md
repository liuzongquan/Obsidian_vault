---
title: "Anthropic 挑战后量子密码"
source: "浮之静"
category: "人工智能"
score: 76
published: "2026-12-01T06:37:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492868&idx=1&sn=4e27e8d51f59725d1ce2a46527c2e8f9"
tags: ["Anthropic", "格密码", "ML-KEM"]
---

# Anthropic 挑战后量子密码

作者解析Anthropic格密码论文传闻：Claude辅助发现的量子算法仅对超大密钥成立，暂不威胁现行标准。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzNjE2NTI3NQ==&mid=2247492868&idx=1&sn=4e27e8d51f59725d1ce2a46527c2e8f9)

## 内容

原创 lencx 2026-12-01 06:37 上海

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4af90777&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FoghJwiaPb1CuOQBSRq6sZGtWpkabBHVhM6Qj7mAgxgHu2Wz6mtteWzibflp7fL1FZfvZyrwUCZx7jH3vGyuVlVvuh4HUibc0j6moST0Y8ibacyw%2F0%3Fwx_fmt%3Djpeg)

AI 不断攻破数学难题，密码学也即将沦陷？

AI 不断攻破数学难题，密码学也即将沦陷。如果消息属实，从 ChatGPT 正式发布算起，短短四年，AI 就已经开始动摇现代加密体系所依赖的一些关键安全假设。这套体系，人类花了几十年才建立起来...

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=04abf75a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoghJwiaPb1CvCtVx4mFSjGtF76icTShDK3jfBTMZ3EsMOgA4c0ZcnwcZsb3IiboClmsT44dIKjEdYGoShHmCiaFxAPhdW65yNexY2znRdsqy91Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

2026 年 11 月 30 日，密码学家 Nadim Kobeissi 在 X 上说，他读到了 Anthropic 即将发表的一项密码分析成果。他推测，研究者是通过提示 Claude 得出这一结果的。他明确排除了 RSA，并公布了论文题名的 SHA-3 哈希。随后有人找到了一个哈希值完全吻合的候选题名，把讨论指向了用量子算法求解某些格问题。哈希可以用来核对题名，算法的证明和实际开销当时仍未公开。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d8acc07&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoghJwiaPb1Ct1SLPkJjIgeAz4C3jxusJwRicZu5lL5UqYGocNSnCdFvwSesyww84nZSJgVrpMHKpM8FAoJ8XHQ0bMETs5HPFkBF9wl3KDz9kk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一天距 ChatGPT（2022.11.30）公开发布正好四年。密码术的历史远超百年，现代公钥密码从 Diffie 和 Hellman 1976 年的论文算起，已有约半个世纪。与这次消息关系更密切的现代格密码，从 Ajtai 1996 年的奠基工作算起，也积累了约三十年的研究。如今，一些格密码方案仍在评选，另一些已经写进浏览器和通信协议。在标准定稿前发现弱点，设计者还有机会调整参数。等方案进入产品，改动同一组参数可能就需要厂商发布新版本，还要保证升级后的设备能与旧设备继续通信。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1def15de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoghJwiaPb1CuxoJEZbRNlgbp4H1soibGQYvJX4rBibFAv5dZ9PgIeGlWVU9dbP9JywVJznDewYRhlMNjCYZQfjPQaJwPn08HOcxpuw0HO0IxAY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 从格问题到标准参数

平面上两支不平行的箭头就可以定义一个格（lattice）。从原点出发，沿每支箭头前进或后退整数步，所有能到达的位置都是格点。下图中，沿 b 前进一步，再沿 a 后退一步，两次位移相加，恰好得到指向最近格点之一的橙色短箭头。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd4f6e63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoghJwiaPb1Ct2XopibNB8qtEJ6rSphxRFvyQpDstG8DHuLTYQrlmaEfl5R9mfKm0wzzoyNl3gticUKYMAeWxRKFpibzxvb2ZwEOgoEpeKe2Y4dE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图上直接画出了格点。求解算法的输入通常只有一组坐标，用来描述生成这个格的那些箭头。根据这些坐标，找出从原点到其他格点的最短位移，就是“最短向量问题”。维度增加到几百以后，同一组箭头仍然可以组合出很短的位移，但要从众多整数组合中找到最短的那个，可能需要大量计算。

部分密码方案使用的模格（module lattice）还带有额外的代数结构。设计者利用这些结构，以较少的数据表示公钥，也能更快地完成运算。求解算法同样可能从这些规律中获益。美国国家标准与技术研究院（NIST）在 2024 年发布的两项后量子密码标准都用到了模格。**ML-KEM** 让通信双方通过公开信道建立共享密钥，**ML-DSA** 用于数字签名，让接收者核验签名者身份和文件是否被改动。“后量子”指的是抵抗未来量子计算机的设计目标，两种方案今天都可以在普通设备上运行。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=656309d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FoghJwiaPb1CuMywFeYpkjMibwJz8YIg4YbHQrFibbxSqznMqAncnib02vCTictoyCrmomCfHZ4WvD85slyAqIbTGT0LicNicDKGwOL5WMY5u9ibib9pU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

以 ML-KEM 为例，公钥里有许多与同一个秘密有关的线性关系，每一条都按规定加入了少量误差。论证一套方案的安全性时，密码学家常用一种叫作“归约”的方法。他们证明，如果有人能破坏方案的保密性，就可以借助他的方法解开一道被认为很难的数学题。拿一项新的数学结果来评估 ML-KEM，还要沿相反的方向核对条件。例如，一个解法如果只对极小误差有效，标准生成的公钥就未必在它能处理的范围内。

量子计算学者 Scott Aaronson 根据当时掌握的信息判断，论文可能给出了求解某些格问题的**准多项式时间量子算法**。典型的准多项式增长比平方、立方等固定次幂快，但远慢于“每增加一维，计算量就翻倍”的指数增长。落到某个已经部署的方案上，研究者还要固定它采用的参数，估算需要多少个能可靠工作的量子比特，以及多少步运算。据 Aaronson 当时了解的情况，即使已有可扩展的量子计算机，这项算法的开销依然很高。把新旧方法放在同一组参数下比较，才有依据重估特定方案的安全余量。

Anthropic 今年 7 月公开的 HAWK 研究已经走到了参数评估这一步。研究者与 Claude 改进了针对这一候选签名方案的密码分析方法。按团队估算，要维持原先预期的安全强度，密钥长度需要加倍。密钥紧凑原本正是 HAWK 的优势之一。当时 HAWK 仍在 NIST 的候选名单上，设计者和评审者可以在标准定稿前重新权衡安全强度和密钥大小。

## 从上游补丁到设备更新

2014 年发现“心脏滴血”漏洞（Heartbleed bug）时，存在缺陷的 OpenSSL 版本已经被许多网站采用。漏洞公开后 48 小时内，Alexa 排名前 500 的网站中，原先受影响的主机都已修复。但研究者把范围扩大到前 100 万个网站，发现接近两个月后，其中支持 HTTPS 的站点仍有约 3% 存在漏洞。他们还发现，部分站点更换了证书，却沿用了原来的私钥。安装补丁可以修复软件缺陷。如果旧私钥可能已经泄露，重新签发证书时还要换用新的密钥。

如今，AI 已经可以帮助维护者核验报告、生成补丁和测试修复。OpenAI 的 Daybreak 就把模型用在这些环节。与此同时，SemiAnalysis 根据美国国家漏洞数据库的记录统计，2026 年 10 月的月度漏洞披露量约为 1 月的四倍。这项统计反映的是公开披露量，其中有多少由 AI 首次发现，还需要结合每份报告的来源来判断。

Anthropic 的开源软件漏洞看板把报告与修复分开统计。截至 11 月 2 日，公司已向维护者报告 5,087 项问题，3,635 项收到了回复。看板还记录了 629 项问题的修复，补丁已合入原项目的代码库。以使用开源网络库的路由器为例，维护者将修复合入代码库后，设备厂商还要把新版库编入固件，完成测试、签名和发布。这项修复在某台路由器上生效的日期，是设备开始运行新固件的那一天。

11 月，Anthropic 调整了与维护者协调披露漏洞的政策。公司观察到，不同模型独立发现同一漏洞的情况正在增加，很难再假定一个问题能在私下通报后保密数月。从 2027 年 1 月 1 日起，对新报送并经过人工审核的高危和严重漏洞，默认披露期将从 90 天缩短到 30 天，让下游用户能更早采取防护措施。涉及协议规范或难以更新的关键设施时，Anthropic 仍会与厂商单独商定修复期限。

## 多出 1 KB 握手消息

网站修复“心脏滴血”时，可以沿用原来的通信协议。Chrome 引入后量子密钥协商，则需要改变浏览器与服务器在连接之初交换的消息。双方通过这组称为“握手”的消息建立安全连接。下图是一种常见的 TLS 1.3 配置。浏览器与网站交换临时公钥，各自在本地算出相同的共享秘密，再据此生成保护通信内容的密钥。网站另用证书和握手签名证明身份。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85c0a9ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoghJwiaPb1CuWLCLiaibUyMlibXuAEfhBMgaUE9hE6I4q1sdgRBzkRz6icibltxwIdmYibCPMKN763GdXlWkAt2z63KXREwHX1Vr9GxkVw8RDqUZBM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Chrome 部署后量子密码时，先改动了图中的密钥协商部分。它把原有的 X25519 与后量子方案 Kyber 组合使用，浏览器发给服务器的第一条握手消息因此增大了 1 KB 多。Chrome 团队在早期试验中发现，少数防火墙和代理把握手消息的长度上限写死了。经过这些设备时，即使浏览器和服务器都支持新算法，连接仍可能在中途失败。后来，正式标准 ML-KEM 又与已经部署的 Kyber 草案版本不兼容。Chrome 把切换安排在第 131 版，给服务器运营者留出了同步升级的时间。

握手中不同密钥的分工，也决定了需要迁移哪些系统。以 Kobeissi 已经排除的 RSA 为例，假设出现一种专门针对 RSA-2048 的实用破解方法，依赖它证明身份的网站会面临被冒充的风险，依赖它验证来源的软件更新也会受到影响。在图中这类使用临时密钥交换的连接里，如果临时私钥已被清除，仅凭后来取得的网站 RSA 签名私钥，仍无法解开以往记录的通信。这种性质称为“前向保密”。比特币使用的椭圆曲线交易签名也不直接受这个 RSA 专用方法影响。

如果前提换成能在实际密钥规模上运行 Shor 算法的大型量子计算机，RSA 和经典椭圆曲线密码都会面临威胁。对一份需要保密二十年的病历，风险从今天传输时就开始计算。几年后升级协议可以保护后续通信，却无法改变今天已被保存的密文所采用的保护方式。数据需要保密多久，与设备需要多久才能换用新算法，共同影响迁移应在何时开始。

## 前沿模型训练暂缓

一份密码学证明可以交给同行事后复核。对开发模型的实验室，还需要考虑模型执行研究任务时，人能否有效监测它的行为。Sam Altman、Greg Brockman 和 OpenAI 主张，各家实验室在跨过一道能力门槛前，都应先证明已有防护足够。第一道门槛就侧重这种监测能力。困惑度衡量模型预测后续文本的表现，可以结合其他评估，用来判断何时需要做这项检查。OpenAI 称，它曾在 9 月暂停最强模型的训练和评估，为安全工作留出时间。对于超级智能可以比人类强多少，他们主张由社会决定，并随安全措施和人类能力的进步调整上限。

Dario Amodei 在《We Must Pace the Frontier》续篇中把等待期放在新模型参与下一代研发之前。如果 Claude 提出原创算法的说法得到验证，它可以作为模型解决外部科研问题的案例。要谈“递归自我改进”，还需要看到这种研究能力怎样提高了后续模型的能力。Amodei 担心，新模型一经训练完成就投入下一轮研发，独立评估可能来不及完成。他建议立法要求，能力显著提升的新模型应经过等待期，再用于增强下一代模型。建议的初始期限为 **60 至 90 天**，Anthropic 计划先试行 **14 天**。其间仍可开展安全测试和对齐研究。他还主张让独立评估员获得接近员工的访问权限，监管机构有权根据风险叫停训练、部署或发布。

Anthropic 另将下一代模型的预训练推迟了至少六周。Amodei 给出的理由是加强模型权重保护，并使模型更可靠地遵循人的意图。他早在 9 月就已提出放慢研发节奏。公开材料不足以判断这项格密码研究是否影响了延期决定。

回到 11 月披露的格密码研究，独立复核可以检验证明，现行标准下的资源估计则关系到是否需要迁移。如果影响限于候选方案，可以像 HAWK 那样在评审时调整选择。如果某种已经部署的密钥协商方式确实需要替换，标准修订和浏览器升级都会有明确的发布日期。用户何时真正获得保护，则需要像“心脏滴血”的事后研究那样持续测量，记录实际连接中有多少已采用新方案，还有哪些设备仍在运行旧版。

## 参考资料

* Nadim Kobeissi 的原帖[1] · Scott Aaronson 对候选题名与量子算法的解读[2]
* ChatGPT 发布公告[3] · 美国国会图书馆收藏的早期密码文献[4] · Diffie 和 Hellman 的公钥密码论文[5] · Ajtai 1996 年的格密码研究[6]
* 格与最短向量问题[7] · 模格与安全归约研究[8] · NIST 的 ML-KEM 标准[9] · NIST 的 ML-DSA 标准[10]
* Anthropic 与 Claude 对 HAWK 的密码分析[11]
* “心脏滴血”修复进度的实测研究[12] · SemiAnalysis 关于漏洞披露增长的统计[13]
* Anthropic 的漏洞披露看板[14] 及统计口径[15] · 漏洞协调披露期限的政策说明[16] · OpenAI Daybreak 的漏洞验证与修复工作[17]
* IETF 的 TLS 1.3 协议规范[18] · 比特币的椭圆曲线签名[19] · NIST 后量子密码迁移报告[20]
* Chrome 部署混合密钥协商的记录[21] · 从 Kyber 草案迁移到 ML-KEM[22]
* OpenAI《People Must Remain in Control of the Future》[23] · Dario Amodei《We Must Pace the Frontier》[24] 及续篇[25]

### References

[1]

**Nadim Kobeissi 的原帖:***<https://x.com/kaepora/status/2127356379153211694>*

[2]

**Scott Aaronson 对候选题名与量子算法的解读:***<https://scottaaronson.blog/?p=10405>*

[3]

**ChatGPT 发布公告:***<https://openai.com/index/chatgpt/>*

[4]

**美国国会图书馆收藏的早期密码文献:***<https://www.loc.gov/item/mtjbib012330/>*

[5]

**Diffie 和 Hellman 的公钥密码论文:***<https://cr.yp.to/bib/1976/diffie.pdf>*

[6]

**Ajtai 1996 年的格密码研究:***<https://research.ibm.com/publications/generating-hard-instances-of-lattice-problems>*

[7]

**格与最短向量问题:***<https://cseweb.ucsd.edu/~daniele/Lattice/lattice.html>*

[8]

**模格与安全归约研究:***<https://perso.ens-lyon.fr/damien.stehle/MSIS.html>*

[9]

**NIST 的 ML-KEM 标准:***<https://csrc.nist.gov/pubs/fips/203/final>*

[10]

**NIST 的 ML-DSA 标准:***<https://csrc.nist.gov/pubs/fips/204/final>*

[11]

**Anthropic 与 Claude 对 HAWK 的密码分析:***<https://www.anthropic.com/research/discovering-cryptographic-weaknesses>*

[12]

**“心脏滴血”修复进度的实测研究:***<https://faculty.cc.gatech.edu/~mbailey/publications/imc14-heartbleed.pdf>*

[13]

**SemiAnalysis 关于漏洞披露增长的统计:***<https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment>*

[14]

**Anthropic 的漏洞披露看板:***<https://red.anthropic.com/2026/cvd/>*

[15]

**统计口径:***<https://red.anthropic.com/2026/cvd/about/>*

[16]

**漏洞协调披露期限的政策说明:***<https://www.anthropic.com/research/coordinated-vulnerability-disclosure-timelines>*

[17]

**OpenAI Daybreak 的漏洞验证与修复工作:***<https://openai.com/index/daybreak-securing-the-world/>*

[18]

**IETF 的 TLS 1.3 协议规范:***<https://www.rfc-editor.org/rfc/rfc9846.html>*

[19]

**比特币的椭圆曲线签名:***<https://bips.dev/340/>*

[20]

**NIST 后量子密码迁移报告:***<https://www.nist.gov/publications/transition-post-quantum-cryptography-standards>*

[21]

**Chrome 部署混合密钥协商的记录:***<https://blog.chromium.org/2023/08/protecting-chrome-traffic-with-hybrid.html>*

[22]

**从 Kyber 草案迁移到 ML-KEM:***<https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html>*

[23]

**OpenAI《People Must Remain in Control of the Future》:***<https://openai.com/index/people-must-remain-in-control-of-the-future/>*

[24]

**Dario Amodei《We Must Pace the Frontier》:***<https://darioamodei.com/post/we-must-pace-the-frontier>*

[25]

**续篇:***<https://darioamodei.com/post/we-must-pace-the-frontier-part-2>*

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=33f9c678&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzNjE2NTI3NQ%3D%3D%26mid%3D2247492868%26idx%3D1%26sn%3D4e27e8d51f59725d1ce2a46527c2e8f9)
