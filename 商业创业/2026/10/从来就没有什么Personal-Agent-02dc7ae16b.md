---
title: "从来就没有什么Personal Agent"
source: "创业邦"
category: "商业创业"
score: 76
published: "2026-10-22T18:06:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650894722&idx=2&sn=508a22fcbe4480245d6db37e0591d7f3"
tags: ["Personal Agent", "Context", "MyContext"]
---

# 从来就没有什么Personal Agent

作者以千问办公开源项目MyContext为例，提出不存在独立Personal Agent，本质是Context加Agent。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650894722&idx=2&sn=508a22fcbe4480245d6db37e0591d7f3)

## 内容

值得关注的 2026-10-22 18:06 北京

以下文章来源于：腾讯科技

**腾讯科技**

腾讯新闻旗下腾讯科技官方账号，在这里读懂科技！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d24d3580&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcYfMwRADOvpDm1DeiaqCtaBaOmOohchiclfibBfNTdmiab2NVX4E9xo6ZWOTGibDQzh34hlSfp5hr18r0fX2k51W08bgajbzom9ZSjxeVPTtZHC8%2F0%3Fwx_fmt%3Djpeg)

有的只有Context（上下文） + Agent

#### 

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1aa737dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQmK3dYQtkw1bDUc0dWviag2lnQgsVgicrkwaqiaA2uuFR34Cmhcib9HQtuw6zQU5XibS7JiaZwOoRk4PY8EiazsfpEZSz7so5fuuB7sO8EMF2ZtTMo%2F640%3Ffrom%3Dappmsg%23imgIndex%3D0)![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650894722&idx=2&sn=508a22fcbe4480245d6db37e0591d7f3)

来源丨腾讯科技（ID：qqtech）

作者丨李彪 上海期智研究院PI，智羽慧科技创始人

编辑丨苏扬

图源丨Midjourney

Personal Agent最近可太火了，从Meta Muse、千问Go、OpenAI dots到Manus Cue，大家讲的都是一个能替你打理生活的AI。

关于这个产品形态，可以回过头看看8月份千问办公的一个开源项目——MyContext。

它可以把你在钉钉、飞书里的聊天和协作记录整理成一份不断更新的工作档案，每条都记着从哪来、什么时候的。前后信息对不上，系统先自己判断，拿不准就来问你，你确认过的结论，模型不能自己改掉。

举着个例子是想说明，Work和Personal这条线在它这里已经分不太清了。

或者可以这样说，这个世界上从来就没有什么Personal Agent，有的只有Context（上下文） + Agent。这个Context如果是工作，它就是Work Agent；如果是你的生活，它就是Personal Agent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=91f0090d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw3BpYk4ibgzsOxlncmQte7yUBcmNgwg9UjP8eiaoxoRjjib9ed5TVLtQaMIBhibC5X6dqovOOfPdxTas0kwTdWKg0iaMXws03njXMAw%2F640%3Ffrom%3Dappmsg%23imgIndex%3D1)

同一个agent，接上什么context，就是什么agent

所谓的Context，就是Agent执行任务要用到的前因后果，加上事情实际发生的地方，它可以是你的App里的订单，也可能是你的手机上登着的账号。

比如我跟Agent说：“周五帮我订回上海的票。”如果要保证六点前到家，就该订早一点的；如果我前一天在电梯里随口答应客户，走之前再见一面，就得订晚一点的。这两个约定既不在日历里，也不在邮箱里。模型再强也猜不出我答应过谁什么，它要么事先知道，要么来问我。

两种订票，动作本身一模一样，但“这张票”算工作，还是生活？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=114ca04b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FQmK3dYQtkw0lHQYfK8yRZVpPQDqBHMDngEWFb8w9K5T08F1EPwNic7BbeXQYfkjdOJUZ6PwLn8OtRMEVZw8xyadpguY9E9sR8Ft6yl8Exiato%2F640%3Ffrom%3Dappmsg%23imgIndex%3D2)

Meta Muse智能化购物

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0e93a19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w5wrEGVRwwiaPQcjibpiahYT0zPEErlmM1icwAxnc0Bfu3icv2I49pcxADF7lYww8vNML5TkajhGu2m1NA%2F640%3Fwx_fmt%3Dpng)

工作的Context在系统里

Context不只是让答案更个性化，而是在定义什么叫“做对”。

比如日常工作上，涉及到合同与折扣相关业务，一句“帮我回一下这个客户”的任务，Agent得先知道客户签的是哪一档合同、公司制定了什么回复口径、用户有没有提供折扣的权限。这些上下文都存在系统里：合同在CRM里，口径可能在群聊里，权限和审批在钉钉、飞书、企业微信这类平台上。

以上这些，都是决定任务执行通畅与否的关键Context。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=44ab2e65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw1laQQa47YfJibdZJhVMfeZTFPFmG28yHOHOWVrZCqIib9qUibz6b8Gj0Mrbf7mmeZKQQ6jQXLyyib6OBhdjN2ibibORPWTK65c6JVOA%2F640%3Ffrom%3Dappmsg%23imgIndex%3D3)

提示词工程vs 上下文工程

年初，美股软件股跌了一大轮，背后有个很流行的说法：Agent会杀死SaaS，企业以后用不着买那么多按人头收费的软件账号。

我不太同意这个观点。

很多SaaS里存的正是工作的Context，客户、合同、库存、审批记录都在里面，Agent要办工作上的事，绕不开这些系统。会变的是用系统的方式：过去是人登录进去点界面，以后越来越多是Agent直接调用。

3月17日，阿里发布悟空时，时任钉钉CEO陈航说：“过去是人用钉钉来工作，未来是AI用钉钉来工作。”他还说悟空“天然就长在企业组织中”。为此钉钉把底层代码重写了一遍，上千项功能改成Agent可以直接调用的命令行，AI不用再去模拟人点屏幕。接进来以后，员工在公司里是什么账号、有什么权限，它就继承什么。

10月14日，腾讯的办公Agent WorkBuddy进了企业微信的通讯录，两边打通账号，在企业授权的范围里可以接上消息、文档和会议。

可以说，Agent冲击最大的，是只卖界面、系统里没有多少Context的软件以及按人头收费的定价方式。存着客户、合同和审批记录的系统，反而会变成Agent干活的地方。

在国内，Work Agent已经有了千万级的用户，生活Agent仍在尝试。之所以Work Agent能先跑起来，是因为工作的Context早就集中少数几个系统里，有权批准的人也都在公司里。Agent继承了员工的账号和权限，就等于进了这家公司的Context。

在国内，生活的Context还没有一套相对成熟的生态系统。

我们的订单在邮箱里，聊天在手机上，至于答应家人几点到家、给哪位长辈回消息要多斟酌一句，可能在备忘录里，也可能哪儿都没记。所以，即便是阿里做个人Agent，也只是先接上淘宝、支付宝这些App。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f561975&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w5wrEGVRwwiaPQcjibpiahYT0zSsWdBUSJRaL8xxhHssPefRrhSRCKFFTvyO0oNl4HVrDTxA2PCXqv1g%2F640%3Fwx_fmt%3Dpng)

美国上云，中国争“端”

突然热起来的Personal Agent概念，在中、美市场有个很明显的分歧。

美国的个人Agent大多上了云，dots给每个Agent配一台云端电脑，Muse跑在一台专属的云端虚拟机里。作为对比，国内的厂商很多都在尝试做Agent手机，阶跃星辰发布了Agent手机，豆包手机助手已经出到第二代。

美国公司做Personal Agent，之所以倾向于上云，是因为很多人用同一个邮箱注册、登录各种服务，银行、医疗、购物不少都有现成的接口。用户授权一次，云端的Agent就能拿到对应的信息。

ChatGPT今年能接美国医疗机构的病历，也能经Plaid接1.2万多家金融机构的账户；dots一上线就能连4000多个应用。出差的机票确认、酒店订单也会进收件箱。Meta的Muse接邮箱时，读邮件和代发邮件是分开授权的。没有接口的服务，只要网页上能办、网站也允许，云端电脑上的浏览器就能去点。支付有Stripe这样的支付公司发的一次性受限凭证，真实卡号不用交出去。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8706ce3a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQmK3dYQtkw0WjMpB4dO5CnoPibib8pXYuiaqbtlg4icMwfib5ohEFpGvxeFJXZhuyezm2ZLnibLJW9yckmuzc3SSMDdcMVhTGibJ0icibpm2iahC5hqV0%2F640%3Ffrom%3Dappmsg%23imgIndex%3D4)

OpenAI展示其Agent产品Dot协同参与科研，跟踪项目执行并滚动跟新图表及注释

国内厂商争相在手机这种典型的端侧设备上讲Personal Agent的故事，原因在于相关服务生态碎片化。

比如，同样一趟出差，信息在中国散得多。

机票在航旅App里，酒店在携程、美团，同事的确认在微信群，改签要进航司的小程序。登录和支付也绑在手机上，靠的是已经登录状态的会话、短信验证码和设备确认，云端新开一台电脑，很难继承这些关键上下文。

为了解决生态碎片化带来的问题，阶跃星辰作为国产大模型的一员，直接下场探索硬件，推出自研手机STEPX Neo。

苹果是美国“上云潮”中的一个例外，反而走的是端侧路线，而原因同样在于Context：iPhone用户的很多Context留在本机，iMessage不给第三方读取接口，照片和健康数据要在手机上一项一项授权。苹果9月开始推出的新版Siri，主打的就是根据个人Context在系统里直接操作。

所以，Personal Agent这件事情上，握着操作系统的公司确实占便宜，验证码、通知、屏幕上刚发生的事，都是系统先看到。但如果这些设备事件和平台接口按同样的条件开放给云端Agent，手机这点优势会缩小。

问题是，手机厂商愿意做这样的开放吗？以及，做出这样的开放，会向Agent开出什么样的价码？更有甚者，如果这种开放很容易，怎么会有“豆包手机”、“阶跃手机”？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2401e1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w5wrEGVRwwiaPQcjibpiahYT0zotCTF2kebByIao1mukeoCXNY3JU0WuJBsy2jtgbt4REff8WQwWR4oQ%2F640%3Fwx_fmt%3Dpng)

生活没有“管理员”

离Context近只是Agent要突破的第一步，这之后还得有人给Agent授权。

谁能授权，要看这些信息放在哪儿。工作上内容可能在同一个平台当中，批准的人和定规则的人都在里面。但生活信息上下文散落在十几个互相竞争的平台手里，没有一个统一的主人，哪一家都可以单独说不。

在中国，最接近管理员的是超级App。

这些App里接得最顺的，是各家自己的Agent。一个Agent去操作第三方的App，并且还是靠屏幕自动化，对方随时可以拒绝；但一个专为自家Agent重写底层的产品，就不会出现这种尴尬，因为改的是自家系统。

阶跃手机尽管逻辑不同——不是操作App界面，而是调用App的接口——但理念接近——Agent执行任务，执行到什么程度，取决于超级App开放程度。

据了解，支付宝开放了300多项服务，美团只开了跑腿、外卖没开；腾讯首批接进来的是WorkBuddy、企业微信和微信读书。

与直接操作App的差异在于，通过调用服务接口，超级App产生的生活化上下文，依旧在平台自己手中，它们只是给手机厂商Agent开了口子，最终执行仍然是平台和超级App本身，第三方Agent只是发送了一个需求，并得到了需求执行的结果。

开放之所以缓慢，还有一个责任划分的问题：工作里Agent办砸了，有公司兜底；生活里订错一张票，承担损失的只能是用户自己。

这个问题上，美国公司和相关产品的做法是先做了再说，平台不满意再拦。

据美国科技媒体GeekWire报道，9月20日Amazon拦下了Muse代用户购物，理由是Muse没有表明自己的身份；Meta此前称Muse看不到用户的密码和支付方式。去年Amazon还因为类似的理由起诉过AI浏览器Comet的开发商Perplexity，今年8月二审法院撤销了一审的初步禁令，但到目前为止，双方的官司还没打完。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=44e47e21&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w5wrEGVRwwiaPQcjibpiahYT0zKGVRyLwpPBU2KKESsGagvpz0Abms0FBSrs9ECxtEltL1xAHE54NmoQ%2F640%3Fwx_fmt%3Dpng)

Context飞轮

Agent产品能够跑起来，依赖Context上下文这个飞轮，而且跑起来之后就会呈现螺旋向上的能力和体验提升。

接入早期，它所依赖的是已经存在的Context，比如邮箱里的订单、手机上的会话等去执行任务，当用户逐步提供更多的上下文，它手里就多出一些原来没有的“内容”：用户批准过什么、改过什么、哪次出错之后把授权收紧了。

聊天里提过的偏好各家Agent都能记一些，办过事的经验则更难得。Agent照章办事，用户交待的资料更少，出错也少了，那么用户提供的资料也就会相应更多。换句话说，上下文的飞轮是否能转起来，要看产品能否正确地记住这些。

用户纠正一次，产品有没有问清原因；一次性的要求和长期的偏好，有没有分开存；事情办完，结果有没有记下来。

之前千问团队开源的MyContext明确规定用户确认过的结论，模型不能自己改，做的就是这一层。

可以总结一下：Agent站在同一起跑线时，比的是谁手里已有的Context多，往后比的是谁的飞轮转得快，差距会越拉越大。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=606ef111&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FQmK3dYQtkw3djUc4k5XwtxmhEXOW04QmBfKibWmxTXgABIjfNxo0SQIhuXMH5iaktnJ3P8icEv63K02iccMaMEIm4sQxfvGQD09ibe2ibmvDrFic4U%2F640%3Ffrom%3Dappmsg%23imgIndex%3D5)

context飞轮的运行逻辑

飞轮攒下的东西归谁，对于工作和生活领域的Agent，结论也不一样。

按惯例，各种Work类的Agent积累的内容归公司，Agent学会的“这个团队怎么做事”还留在公司的系统里。而生活里攒下的上下文，按理该归用户自己。

只不过现阶段，用户实际能带走的不多。

ChatGPT和Claude能导出聊天记录，Claude和Gemini能导入别家的记忆摘要，Gemini还能导入聊天记录的压缩包。能带走的基本是聊过的内容，但授权边界、纠错记录、办到一半的任务，目前都很难跟着走。

带不走的这部分反而会成为Personal Agent的壁垒，用户换一家，飞轮就得从头转。至于壁垒有多高，要看规则会不会像当年携号转网那样，要求把这些也做成能带走的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2345d7f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w5wrEGVRwwiaPQcjibpiahYT0zia4MjS8nmToDOYAq6FD3Nu5j6fV3jv92I5Sttdl2TicZprnPYiamz7fSg%2F640%3Fwx_fmt%3Dpng)

谁来定义“对错”？

模型现在是可以租的，比如苹果的下一代基础模型，就是基于Gemini定制的。但Context租不到，只能握在“自家”手里，或者靠飞轮一点点攒。

Context可以定义执行任务的“对与错”，掌握Context也就握着这个判断标准。在这个前提下，飞轮转得越久，不仅积累的上下文越多，Agent也越清楚对用户来说“什么叫做对”。

但障碍在于，掌握着生活Context、转着这个飞轮的大多是各种在线服务平台，包括订票、订外卖等等。这带来了一个很关键的问题：生活里的“做对”的标准，本该由用户自己定，实际上替我办事的Agent，往往还夹杂着平台的利益。

Meta发布Muse时专门承诺，对话和虚拟机里的数据不进广告系统，但这也只是一家公司的政策。一个替我在商家之间做选择的Agent，它的排序依据是不是透明的？我自己的偏好能不能强制锁定，而不被平台结合自身利益进行优化了呢？

最后再call back一下前面提到的订票问题。

等Agent能把周五那张票订对时，其实我想问的是：它订的是对我最合适的那张，还是对平台来说，最划算的那张？

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=776b167c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w4kibIzaicuHFcehC0xAQJkwXQlMIl3OGSCIN5wqB7mOUyuXMGIDU3r8RzxP7pcqppn01aGicehFicq8g%2F640%3Fwx_fmt%3Dpng)**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=748e36f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F03KNO9Fib2w4vwgRlwq2uFGLSGoGz6vrxSDBwlvePGicDdY5wNIbIJpHx2MDNRHyibiaCsmSCbUusybibPytLRrTtDQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1)**

**![](https://mp.weixin.qq.com/s?__biz=MjM5OTAzMjc4MA==&mid=2650894722&idx=2&sn=508a22fcbe4480245d6db37e0591d7f3)**

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa178998&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FcYfMwRADOvp2q1L3TMogseicnXjcvpN8UP29AFV0aaEfGvG5y7FlJjO7ApBPaOfupUCJhAjmO8UwsqY7AhlBhDymAaagxOhZibF7K4lpmwv2I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://wenjuan.cyzone.cn/s/CQFOV3?openid=)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=70015f24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F03KNO9Fib2w6XowUDme4ZRQLYcNZwLlPZkxEYObRHrKKvYXjLDOgHDhiaoRKeibYvqg1GjCrCicOELwqBovD7jm2Sw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=60c742bf&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTAzMjc4MA%3D%3D%26mid%3D2650894722%26idx%3D2%26sn%3D508a22fcbe4480245d6db37e0591d7f3)
