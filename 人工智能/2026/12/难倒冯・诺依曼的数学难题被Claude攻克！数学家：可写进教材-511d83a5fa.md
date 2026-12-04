---
title: "难倒冯・诺依曼的数学难题被Claude攻克！数学家：可写进教材"
source: "智东西"
category: "人工智能"
score: 82
published: "2026-12-03T23:52:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815818&idx=3&sn=b27e88d7298ff358e5c6ceae42ab11da"
tags: ["Claude", "不变子空间", "Lean验证"]
---

# 难倒冯・诺依曼的数学难题被Claude攻克！数学家：可写进教材

Anthropic公开由Claude撰写并署名的论文，以反例证明希尔伯特空间不变子空间命题为伪，经Lean形式化验证。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815818&idx=3&sn=b27e88d7298ff358e5c6ceae42ab11da)

## 内容

原创 孙小雯 2026-12-03 23:52 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69b9cf18&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4AcupBe1cn7PfFGFhOfXedmEObs7XibvmFmW09gxEYS05hPR3HFRV0rEGia5iaicj0enaTUVBeR7jiclZcd7n5CpFm9cWSZGYlJ55bzSUw%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fea197b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4AcuoHClTGQFsbuts9rkFCWibhBOpJGNpvVXBezGcV85aTa9a5WjR9CQX0Lm2uyqqqc95hJUgXzhyJaSMKOzeaTjn1Hrbc0fsHOFkc%2F640%3Ffrom%3Dappmsg)

**曝灵感来自OpenAI。**

**作者 |**孙小雯

**编辑 |**云鹏

智东西12月3日报道，今天凌晨，Anthropic在GitHub仓库上传了一篇由Claude撰写的数学论文，宣布其通过找到反例，证明“**希尔伯特空间存在不变子空间**”这一命题为伪。该命题曾困扰数学界近一个世纪，相关证明已**通过Lean形式化验证**和Anthropic内部人工审查。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=846670a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuoUnH6WTK3HGMic9ZSLVazrYF3P9a8luZeM7fCnI4UL6Q8u1VJDC8gWic7QCzQrO7j22OFicGhYGpG8n5Gz7Sdy3dCkA9MKEHevno%2F640%3Ffrom%3Dappmsg)

▲Claude完成的论文（图源：Anthropic）

该论文**共5页**，**仅由Claude署名**。Anthropic此次还一并公开了论文的LaTeX源文件、Lean 4形式化证明代码，以及数学命题陈述和自动核验配置，并附上说明文档，记录文字证明与形式化实现之间的差异。其他研究者可以据此复查命题、重新运行形式化检查，并核对证明细节。

GitHub记录显示，有两位数学家共同提交该篇论文。亚伦·莱文（Aaron Levin）硕士毕业于加拿大阿尔伯塔大学数学系，研究领域为无限维巴拿赫格上的算子。拉尔夫·弗曼（Ralph Furman）是Anthropic的数学家，今年8月曾参与核验黎曼猜想的研究成果。

波兰亚当·密茨凯维奇大学数学与计算机科学学院副院长、数学家**巴尔托什·纳斯克伦茨基**（Bartosz Naskręcki）称，Anthropic公布的反例采用了简短的分块构造，并附有Lean形式化证明。他感叹，“这项成果很快就会被**写入教材**”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c55994a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcupQAibY5n3C5ibTNS1hUMGlQ5TEn326QIuRaHaibVz9gicTt1b7EOlNzpYroYy5GI1amvJzsasj6ljkAcdLbZKibk2bqziclmXXdWRJg%2F640%3Ffrom%3Dappmsg)

▲纳斯克伦茨基的推文（图源：X）

截至美东时间12月2日收盘，Anthropic股价创下**上市以来收盘新高**。其股价收于111.78美元（约合人民币749.8元），上涨0.92%，总市值约1.53万亿美元（约合人民币10.26万亿元）。按收盘价计算，较83美元的发行价累计上涨约34.67%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e91b23d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuqqUP0Q0muKjhsIteWqg4oBCyhMKrLibMLHoX5nbysC50YABRyLYFELa3UVRbsS8vlJHDicJWzLUxtynLLvFmyuoEgycvBDYIibWI%2F640%3Ffrom%3Dappmsg)

▲截至收盘Anthropic股价走势（图源：stockanalysis）

***01******.***

**世纪命题被Claude证伪**

**菲尔兹奖得主17年前曾预言**

**为什么希尔伯特空间问题会困扰数学家近一个世纪？**

希尔伯特空间上的不变子空间问题属于**泛函分析**中的算子理论，其研究源头可追溯至计算机之父约翰·冯·诺依曼（John von Neumann）在20世纪30年代开展的研究。他证明了某类**特殊算子存在**不变子空间，但**未能证明一般情形**下该命题成立。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e7aaafb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuqEeLUiaM9XHTaiahYqx1Qm7eOQ9LiaBWJetZKTCYticsYlYtESdpyHnO0cmT07BgcpgR1ZP1jaIgjIianagAuc8LwliaazTaoZLLl9Q%2F640%3Ffrom%3Dappmsg)

▲约翰·冯·诺依曼（图源：百度百科）

算子可以理解为一种变换规则。比如，将三维空间绕竖直轴旋转，经过原点的水平面上的点，旋转后仍留在这个平面内。这个平面就是不变子空间。“不变”指点经过变换后仍留在其中，点本身可以移动。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8626ab8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuocE86AEvcPT1hwYGsJpVu7x1YJEd8oVUE7jjuLOKm3Vwic5Hzn6WhZcYQ63KqnvFJ3QUDvzRSBTB3tNwHhIGGH0IAExkrySAFs%2F640%3Ffrom%3Dappmsg)

▲绕竖直轴旋转时，水平面内的点仍留在该平面内（示意图）

找到这样的子空间，数学家就能先在一个较小范围内研究变换。本篇论文涉及的不变子空间问题为：到了拥有无限多个独立方向的希尔伯特空间，每一种符合条件的线性变换，是否也都能找到这样的较小空间？

这个问题的难点是，在至少二维的有限维复空间中，数学家容易证明非平凡不变子空间存在；但到了无限维希尔伯特空间，有限维的方法无法直接沿用。

数学家此前虽然证明存在特殊情形，但**未能证明一般情形**。1998年菲尔兹奖得主蒂莫西·高尔斯（Timothy Gowers）早在2009年的博客中就提出过一种可能：这个命题之所以难以证明，或许是因为它本身就是错的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef0445c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcurL40Bs65tjHfdNXvx9rqWKL8L2h4XVlA4ibuSjJGJHMAOwRcE3ATk87WEQrAIZiah5bJicDLiaddHEBs8N8HRqew2GwD5YObiblgGM%2F640%3Ffrom%3Dappmsg)

▲博客原文推测（图源：高尔斯博客）

此次Claude的发现则证实了高尔斯的猜想。其在论文中宣称找到了该命题的反例，即在无限维希尔伯特空间上构造了一个有界线性算子，并证明它只有零空间和整个空间这两个闭不变子空间。

高尔斯在X上转发了这篇论文，打趣称“**也不该太惊讶**”。他提到这篇论文篇幅很短，值得一读。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2c26443f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4Acury8F8ywXfEvIZib9LicWxLhF4QtibziaUQ2XJOdMskalSmndJOHDAs6e6ibucPGGA61DvZAxErVqr5L51MxySnEK1HUrnYptlKTj00%2F640%3Ffrom%3Dappmsg)

▲高尔斯的评论（图源：X）

***02******.***

**两位数学家曾称命题成立**

**Claude破解借鉴OpenAI成果**

该论文末句提到了数学界此前对这一命题的争议，有两位数学家**曾声称证实**这一命题，此次却**被Claude推翻**。

这两位数学家分别是瑞典数学家、美国肯特州立大学荣休教授**佩尔·恩弗洛**（Per Enflo），以及美国中央康涅狄格州立大学计算机科学荣休教授**查尔斯·W·内维尔**（Charles W. Neville）。两人均于2023年在arXiv上提交了预印本，声称证实希尔伯特空间存在不变子空间。

其中，恩弗洛尝试通过逐步逼近，构造出所需的不变子空间。但他在2024年的报告中承认，这一方法**在某些情形下并不奏效**。

另一位数学家内维尔则借助前人建立的等价关系，将原问题转为构造“中间子空间”，并声称完成构造、解决了原问题。不过截至目前，这两篇论证在数学界均**未获得普遍确认**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82b85e4b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcurUywxgFhqN7V7p1LicR613tNHs8iaLmfzxtFUsbLENxiaCCU8lMAkGAr2wEHMCNS5S64lgVEphNslYib86fzwXliaTHsjAqx7h6ziak%2F640%3Ffrom%3Dappmsg)

▲恩弗洛（上）、内维尔（下）的论文标题与摘要（图源：arXiv）

有网友心疼恩弗洛：花了这么长时间，结果却被AI秒了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f320238&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4AcuqEFRcmRWuTQ5RWIMYTia5yZ4iaySoPX0d2icj7Jj51YfTmcicH0pacoFicNXcHksIpQ2o9xRCDCrMCYtmibrdJFAlCruDFGFQyDLbib0%2F640%3Ffrom%3Dappmsg)

▲网友的评论（图源：X）

有趣的是，此次Claude的研究还**建立在OpenAI的研究**之上。该论文称，11月5日，Claude通过一篇综述，读到了OpenAI今年10月公布的超不变子空间研究，并从中获得启发。

两项研究都采用分块构造，但OpenAI用投影将不同模块分隔开，这种做法仍会保留普通不变子空间。Claude则通过小扰动连接不同模块，进而构造出一个没有非平凡闭不变子空间的算子。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=570f4875&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F8Eyv4o4Acuqd9HnkibHMuaaxlpXp4aM6obREV1bsiaVRELRXQG58ic9BD8rDc5kRLSG9gj0yialdGKZaC7DjvCxUh2sQ6SIf9TAnyutib8pmicFZY%2F640%3Ffrom%3Dappmsg)

▲OpenAI此前公布的超不变子空间研究论文（上）、Claude论文介绍其与OpenAI此前研究的联系（下）

***03******.***

**结语：数学突破接连发生**

**2027年预训练研究或迎集中突破**

此次Claude单独署名论文，并在OpenAI的基础上推进研究，也表明AI已经开始在部分数学问题上比人类走得更远了。它不仅可以把研究建立在人类此前的智慧之上，也可以借鉴其他AI的成果，继续向前推进。

今年以来，AI攻克数学难题的成果接连涌现。这也呼应了此前OpenAI首席科学家雅库布·帕霍茨基（Jakub Pachocki）此前的判断，当模型的对数困惑度降至0.75左右时，就可以解决七大千禧年数学难题。最快到2027年，AI将可能推动一批基础性预训练集中突破。届时AI还会出现哪些新能力，人类仍无法预料。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=30f34285&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4Acuo6QgWG1khhLzE6v3PcF48D8flNzoAeUCdqI0mCAhIT26HPvPDUqbiakqAM69eqdybFLS7vIAr93sqlVgYwl5ssZicgBWvNnPlDA%2F640%3Ffrom%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6334c9f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcupsY7zZODYCbh1I2zSUtBPd5BzwCI3JZadJ3YK2BPYm56wShQ0lhCQhnqbIoFxmnhiazE3CEIpLKc8kl0AC8yNqLV0PZ8SsfcWY%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=50ea1929&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcurMOdficQXMJNmgUxuHFwNXTawedJICD1T3oAB35nKVVd3yzqFDiacGXOj68ibR6pxjkPHy4icEZu7eRzDGINvjXZDNicf6AW5dp13E%2F640%3Ffrom%3Dappmsg)

12月15-16日，智东西发起，智猩猩主办的2026中国AI智能体大会（北京站）举办。为期两天的大会由“开幕式+论坛+研讨会+展览区+交流晚宴”五个部分组成。大会议程即将公布，[【戳此了解大会更多信息并抢票】](https://mp.weixin.qq.com/s?__biz=MzA4MTQ4NjQzMw==&mid=2652815325&idx=1&sn=625c890551533e204fe0c4369d8f1c9a&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f65b0608&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F8Eyv4o4AcuozwogRPq4NicSZ4jrr7MhR1iceB1cH1SrBtHwUlZVVCcDlh4rXah35ppImSD1ziaNahkK7ich3MTB9UuKibMqNQMvvNn333ZUrzicP0%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acc98126&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqtCJxelvJpo8AQmdxxmXiag8mVxjooNuEplw0PkJS58UIohucjFm5ODlMq41Z0atyCZNeINXZBbkf6YO82Zqm4iaGnjMVPic48ibs%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5e546a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F8Eyv4o4AcuqiaapbolVfMMUYI0ib8ia2Tib5BpOk9j7YGggribDcncrHRIhibIraw64f8icfWdicSrZS6pmBa7ohshBfOAUxgmz6ZhkNicMNChzaz66c%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=83d38a72&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA4MTQ4NjQzMw%3D%3D%26mid%3D2652815818%26idx%3D3%26sn%3Db27e88d7298ff358e5c6ceae42ab11da)
