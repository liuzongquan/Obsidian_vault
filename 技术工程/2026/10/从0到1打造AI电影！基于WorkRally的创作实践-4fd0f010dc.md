---
title: "从0到1打造AI电影！基于WorkRally的创作实践"
source: "腾讯技术工程"
category: "技术工程"
score: 72
published: "2026-10-20T17:48:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649804711&idx=1&sn=1add203ae7aaa06235a346eb6ee940e2"
tags: ["WorkRally", "AI漫剧", "创作流程"]
---

# 从0到1打造AI电影！基于WorkRally的创作实践

腾讯工程师分享用WorkRally单人十晚制作AI漫剧《龙舟》的完整技术流程。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649804711&idx=1&sn=1add203ae7aaa06235a346eb6ee940e2)

## 内容

原创 腾讯程序员 2026-10-20 17:48 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=187ae208&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907D6Hibk2icLMRHiaG1YGwJPQfKK7DlibhicZ23VGMicIvMyrHKtJKstBzCIY0N15GvSxw3QxCMWgcHgIyib3CmTPuibt3nzK1kRFlt1d8%2F0%3Fwx_fmt%3Djpeg)

1个人10晚用WorkRally做了部电影AI漫剧

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1131f926&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fj3gficicyOvasVeMDmWoZ2zyN8iaSc6XWYj79H3xfgvsqK9TDxOBlcUa6W0EE5KBdxacd2Ql6QBmuhBJKIUS4PSZQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

# 作者：hangyh

1个人10晚用WorkRally做了部电影AI漫剧【龙舟】，本文将全面分享电影AI漫剧【龙舟】的【AI制作技术全流程】，借助AI完成一场和老同学最后的告别吧。

**突然收到了老同学去世的消息，几周前还在和他聊下次来北京或者回老家要吃饭好好聚聚，连一句再见都没来得及说。**

想起上学一起参加学校比赛，我们说活着这一世，**要给这个世界留下点什么自己存在过的痕迹**，于是创作了这部电影AI漫剧【龙舟】，参加了【PCG·AI漫剧主题赛】，拿到 🏆【亚军】。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9df62bb7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz905d5Fia8TSf9ic6icbGduibquGCs8UwfzibOR6jnRiaHNouUYyGumxrDRT44cv4yESibkfqiat1BXJHeykonNdo3EaNcDYnsZev9SjA1xc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1个人10晚用【WorkRally 我可接力】做了部电影AI漫剧【龙舟】，本文将全面分享电影AI漫剧【龙舟】的AI制作技术全流程，**借助AI完成一场和老同学最后的告别吧。**

## 90s高燃预告 - 电影AI漫剧【龙舟】

## 全片 - 电影AI漫剧【龙舟】

## 海报 - 电影AI漫剧【龙舟】

![龙舟海报](https://wechat2rss.bestblogs.dev/img-proxy/?k=4173b796&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz905ibMWGDM0YlyVxdT6QBPHcTqAWgp9I9HtePB9LG3U09DUib6d9UiavDeiaaBcehREY14exXuBAaNOSA6swZchkiaIRibicydOdiaRPRCM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

## 【龙舟】AI原创主题曲

**👗 女声版：[QQ音乐链接](https://c6.y.qq.com/base/fcgi-bin/u?__=pgrli4q8Mmhf)**

**😄 童声版：[QQ音乐](https://c6.y.qq.com/base/fcgi-bin/u?__=Qn4vAWq8M1qG)**[链接](https://c6.y.qq.com/base/fcgi-bin/u?__=Qn4vAWq8M1qG)

**🎩 男声版：[QQ音乐](https://c6.y.qq.com/base/fcgi-bin/u?__=OGC5ENq8MU1i)**[链接](https://c6.y.qq.com/base/fcgi-bin/u?__=OGC5ENq8MU1i)

**[QQ音乐 - 龙舟电影原声带 - 专辑](https://c6.y.qq.com/base/fcgi-bin/u?__=83vheQMJMHfG)**

![龙舟电影原声带](https://wechat2rss.bestblogs.dev/img-proxy/?k=888fae4f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz907HM60tPBWF6ocTT68cwoxAtgIl3wiciaVlicHgjw5W2ialPVpvFcCQxhS6gDuFJ8JaibBDCR2DKrpxyRXFkpZn9wtoS5XwFFkPxcicw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)![QQ音乐专辑页面](https://wechat2rss.bestblogs.dev/img-proxy/?k=29740917&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz907WxFTyia8NwPHwKwPQkdMzaSWuLJqIhXXVOYYicITNVtQBMzRCP1jvZENh0Fia1kwt5whx1OmPZdatAZCo6MEMuBUQo8icc2vTQlo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**更多6首原创【AI配乐】可在[QQ音乐](https://c6.y.qq.com/base/fcgi-bin/u?__=83vheQMJMHfG)上听。**

## 混元3D - 【龙舟】游戏场景AI生成

将【龙舟】电影中的教室场景设定图给到【混元3D世界模型】一键生成游戏场景建模，甚至可以在里面行走游玩。

![教室场景设定图](https://wechat2rss.bestblogs.dev/img-proxy/?k=16ad0d52&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905ZSR6JnN5nTyJGtDqGDficIjp8AiaV7FibqlgRWaicIkYR1ibiajDc9x0t6vZBaSBxmeQOmwsugFFt24ehSVYL0cRRds43AV2OocicibE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

## AI创作全流程

| 创作环节 | 使用工具 |
| --- | --- |
| 剧本创作 | 混元 |
| 人物文字设定 | 混元 |
| 人物画面设定 | WorkRally 我可接力、Venus、即梦 |
| 场景与道具画面设定 | WorkRally 我可接力、混元、即梦 |
| 分镜画面生成 | WorkRally 我可接力 |
| 动画与音效 | WorkRally 我可接力 |
| 配乐 | Suno |
| 游戏场景搭建 | 混元3D世界模型 |

### 1. AI辅助剧本创作

整体剧本用**混元写了个大概，然后人工强参与改了3个晚上**，一开始有些想法放进来发现有些冗余，定了剧本故事在做的时候也会发现很多不合理的地方，就一边做一边改，到最后几天剧本故事其实也是一直在微调，**AI能给的是一个格式很好的基础剧本，但是亮点和逻辑细节还是需要人工自己的想法调整**。

【龙舟】详细剧本👇<https://docs.qq.com/doc/DQ0FzU0tQVm9QRmRv>

### 2. AI文字设定脚本

这里主要让元宝根据剧本给了我一些人物文字设定和人物关系图，方便后面的人物画面AI生成。

【龙舟】详细设定脚本档案👇<https://docs.qq.com/doc/DQ1Bha2NMUEtORXh1>

这里是直接将剧本整理成文档发给元宝，让整理出剧本中的人物设定脚本方便下一步的角色形象生成，这方面的需求元宝的表现很好，在剧本确定的情况下，不但**给了我角色的详细人物小传，还自动补充了人物关系图，人物视觉倾向，人物心理弧光，以及人物表演建议**，这些细节可以更好的帮助理清整个故事逻辑。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4667640b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz904hN7h5aSBIqiapSsdreNxcfwM81BVysxHvApOhsmX9UPJLI9DCicvvians3sdCvL1VzKOEhniaGLtBhQGJZiczbuicB2q17el61YYG0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**人物关系图谱**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5603299c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FKVER9adz904s5DibbASCak7kbvbxSUsDJTQGyzq9EPgxZvJR7FtGDrAvXyL18ZMibhPFyOSdM4S4suMdFQic1KUM9zKm8wicIRANy7bbia0ZUbpA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

其他详细的部分放到了文档链接里，想仔细看的话可以直接访问链接。

整体上看来，**混元能够通过上传的剧本文件，比较好的归纳总结剧本的人物关系，并根据剧本内容给出画面的风格设计建议与比较生动的人物小传**，这里我是挑选了一些比较符合自己想法的设定开始了人物的下一步画面设计生成。

### 3. AI人物、场景、道具画面生成

接下来我这先定的是人物角色卡，结合混元给到的人物小传建议，并自己的人工二次加工，开始确认每个角色长什么样子，穿什么服装。

画面风格上这里选择了3D动画电影的风格，场景上主要想贴合真实的童年回忆，所以会比较写实。

**AI工具上主要是在WorkRally的无限画布中进行**，做的时候是4月份，刚好GPT-image2开始火起来，刚好看到**司内的Venus平台接入了GPT-image2的接口，就结合着用了下**。

#### 3.1 AI参考搜索与画面风格确定

设定的画面参考利用了元宝的检索和画面生成功能，**让元宝直接帮我搜索了很多05年左右的乡村稻田参考图、人物参考图**，并结合着来生成人物与场景的设定画面。

![元宝检索-庄稼](https://wechat2rss.bestblogs.dev/img-proxy/?k=d540b36c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904sCdoM1ooUTonBF2vWdt6VPkRczAa8kUPF7oE4BMJDBnjmvRmkB0Z4ysgh9T3aaNgAXsp8KKoXSVkygqvvpm7d95NP8WqrG2k%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-庄稼答案](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a831762&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz907p5SU7NoJD0n0ZVoqHeAqRk5DL81BtIa5KdRUKmyc1SOWGVE3qMqI6ZNubfoLjYhPcdVpqtMlMM0YlQb4BCkSwtJRZndu8xl8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-稻田](https://wechat2rss.bestblogs.dev/img-proxy/?k=926fde74&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz9076GK0dxnFBm8dRNZ8I8VdyZtiaHKMCHBxzaISZyWrUkcvxYcNwkRRmjbwFTWCKq8xFXEbicv0nArzcC4QUx3NnCzLcibvtbA7V0w%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-稻田答案](https://wechat2rss.bestblogs.dev/img-proxy/?k=42b19d6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz905hCnpS3Lc1H0Ax08vb7g4ia6tFok60s0UVYian0DfvUY1mGUTvTqKC0ly8iaiajCqBRwtsneCwibII9vIrZ0OdwwQSp0XhPDAHuic78%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-梯田](https://wechat2rss.bestblogs.dev/img-proxy/?k=1aec2053&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz905FKbzEKOWqLjkOuwqvhh5eubyBgxffuauMngZMOI7fuiaaN0X3n1wbTjFk0wS5C5Xh8Yib3KrNOphbJhAoysklE30qCekdrE2p8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-梯田答案](https://wechat2rss.bestblogs.dev/img-proxy/?k=96ade07d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9077U7ehyb7xYduiam3OcLJ5Z37BVyNH8Z9IzXpEwxE9HXtwtZKav7vWoeicmxSNdJgzWQjlgoJbhxuG45wTesFO6UuD34WibCPTyk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-收早稻](https://wechat2rss.bestblogs.dev/img-proxy/?k=295d030c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz90671ISBiaypLDUiaP6YJIT45UpDG5uWnU1fmJrKFyKAtrBappYibiaL3oh8CcZygWjCsplT4WP2CscHGsT9MKU4eicHSJ0JQxlYu8DM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-收早稻答案](https://wechat2rss.bestblogs.dev/img-proxy/?k=aad10f50&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907396ds9aoH74xIQkgh1Gzs8Uh2C1wfKvcibbuLpHT4d6Jeicou2XH7yoCUic4sw7ubSFKfw8ibMoKPq6OQNA3kRicWNJ5p0Se7FibTA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-梯田参考图](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd2622e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907RWJvAiapSXVicZesDJlVSw7E7BiaEa7Pic0NflNSHNw8FGApGib16SDcibgulE23z7svtUXYSGI1MNYiahVicnC5t4nSIfqibTD6iclQZI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝检索-收稻人物参考图](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a2f25a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905wc5icAPZOcprt7LSRUnGklicvYvvATA8KlTHORJBWEnqNtYQejoTkTpWzEkBgGZ2FqNlv0l6EblHar1kJnTS4HgGah7ibjcpvpM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**搜索这些参考图主要是不想有基本的常识错误**，比如6月的南方乡村的农作物长什么样子，稻田的颜色该是绿色还是黄色，人物和稻子的比例等等，为之后的人物设定图和场景道具设定图生成提供正确的细节方向。

风格上，选取了3D动画风格。

#### 3.2 人物角色画面AI生成

接下来就开始生成人物角色画面设定，工具上使用了[WorkRally](https://workrally.qq.com/)我可接力、三谦（image2）等回切换。

![角色三视图全家福](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ccd9f2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907zARdAicDIm5UTyqyBlpWGnlPeiaHmq7bdk00Yst8YhqXCL32RCKc7FXOibuxpqAgibrNMiciaN0AEP56b4oqKZEk1ibvMEtlpu0DXyc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3598ad7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907u8Qf2IXmEicsPgMls9eb8xy2QK53OOmiaTpEndOnhCSzhB0DcZDjjkiaBFdhRZCaIhd08bfOZEFo4HSbTJiacC8pg9M9bHt0puPo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**选好了基础的正面形象设定后，让AI继续生成人物的三视图备用**

![小航三视图1](https://wechat2rss.bestblogs.dev/img-proxy/?k=4374c418&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905iag9A6MDTGFblwJkEibI28LyP21icleoL9BxbYWUMEKP8Or1yJXM6NHz8lf46838aylypmD7lNwoJrEA90PaFqtbbn6LfG3824Q%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![小航三视图2](https://wechat2rss.bestblogs.dev/img-proxy/?k=96051594&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9073M7mcGv3bBFRYonH8Gvu69N6tktMNYaRbzrw2s5HWRyoSS8xJicUDOtc4Hoc2MRjNib6lsbFnuOEmcLPiaeGYMxehhUy7nlsB0c%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

#### 场景设定1

#### 3.3 场景画面AI生成

场景画面主要想还原05年的真实乡村场景质感，刚好4月GPT出了image2，很多人用image2输出千禧年的照片图，看着就真的像是老照片，也它生成了很多场景设定图。

![场景设定2](https://wechat2rss.bestblogs.dev/img-proxy/?k=98cb335b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz904DhicFlVe3LBxjBVVDiaq8BeupkHDnWcricIOTjwMYNtyJvoZsMy2Eo3dmturib1qFhicrbrue339NXBkwicYpUMhpc4aib0xI5wduEk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定3](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc616e9a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz906PFd1ejEjbo7oAcYSDStqukyYQQRxvmVC2ViawhWWPSFiaUR2p1DUVaiclcRhuHtC8PVOBianMQkBmSRygsTE7tiaI98d2e4nrnctk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定4](https://wechat2rss.bestblogs.dev/img-proxy/?k=d65282d0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz90757ztmAueI9fqiabUBvHdbTg51fIicH8MC1kXzH0gicSBbsXZfQEBjLb5LuoM0pcfQnIkBgq9dx8Jcszic7KBV1ySFjibOxcyjntM8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定5](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1159682&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905W5DP95wnP0KzLciaWhptRUZiaZicxwkoZedibdj1jQzyyzibZkK7F3TX4niatEYpAHCw0TibBvzz5Bic1SX2wkFF1kZXnoxgFserqAwk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定6](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5a26d89&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz906mTwjqV6DnQy9wVAsHAMnG1h8kbzXUQbsCicQiahE1PRTGnzIicLHa5A52XPvDu874QeIj4p5GAy938lFcC9xDMqSxVJrLzeLPCw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定7](https://wechat2rss.bestblogs.dev/img-proxy/?k=eddb16a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907FicUtoicKOqL0qOZYpU825OqEic8VeRu3Jn1H5aI3Dg0icLLAURzRenM7vagbaemmPlJZzQEIKmNqPW2mDP4v3hg8ndt98gw0YdE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定8](https://wechat2rss.bestblogs.dev/img-proxy/?k=915febe3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9064pyuEIicCibe16Pd3HBSaa3GVF9GQ9zR4icMlJWNkuMia7fkj9Asbmcxl5MY1ic7zibl7IQSTslCibfh0vkhzrwlllDlHNcmcaib8bXI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定9](https://wechat2rss.bestblogs.dev/img-proxy/?k=ae980578&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904b1NMWROOMOmc2T9GO2MoicWlgLtAYqRUvByAkLjZuMvMTlhFU02MkOq77O8SiaqCYVzOxJ2Se3W6bIVCWFEROy8rTFU4tv9P2k%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![场景设定10](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e99f9fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9071J0TYQA842ic8rUquoD2pNQxiaOeYy11ZuOH9sicwViaf1VNzHJc4L53n5Jq4374smDUKpyxGGbibTKgS2VViazgS9BZt0Wib0l9EmE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

#### 3.4 道具画面AI生成

龙舟剧本中比较重要的道具就是两个孩子做的手工龙舟，这里用元宝设计了很多平面的手工龙舟设定，然后用Nano Banana Pro转换成3D风格。

![元宝-平面手工龙舟设定](https://wechat2rss.bestblogs.dev/img-proxy/?k=be4f045e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907oCctFLd2EPGe4aZVfaBR6pmetu2icOqgnPbaz26bZtoLfjiaOQjD4V4B3z0eaprOEq0LRkw86jc6f4UjiceZicoTHmUJV2v4tqbA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![元宝-平面手工龙舟设定2](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ed43b49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz906QbgutyC3BCiaeqdogYSLNcsV6kAqNGENIjFqnFibLE87cgForTOWKbR8jBbicjqnxQx5mH2mV8W5G5WIzaKXgIKvJowqYV8PwQ4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Nano Banana Pro-3D龙舟1](https://wechat2rss.bestblogs.dev/img-proxy/?k=585b2569&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904G9vQ0muicSfMyaicI34nGdRfbXH27VicAaCh88Bib58N1BTRWjj1oRIJUG5k1onK8icAmXIst2icSu6icW22J61GJSYCv55GrMUzMbU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Nano Banana Pro-3D龙舟2](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab24f99d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9045A7eaGa7V9knSRnd86zzsIeiac51uTDnR090zOwGiat5ThWTywccvrHDyicJCqrtMAbiccRfEodysB6WkH57yDpD8hp9Ny3UDewo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Nano Banana Pro-3D龙舟3](https://wechat2rss.bestblogs.dev/img-proxy/?k=15c7f1e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz905vnib78IFQGLpIbGHCvoQ8b9Vt12eBwR9FSVEp02oKIIW4oibgQqsAOobhm4UVow1ZwVg1DiculBicqhYU0X0oUw5Ouk4maIt5wA0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Nano Banana Pro-3D龙舟4](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e555700&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz907V8ibjePnhomCVzFkppEqzK8pFwuso8Wy15rYQnw4HiaHViaVibxibLxSvibnjHVouIJNXibrrrcSkJHBicIoVPYmZq22AeGMhnEyndqk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

当然废稿也很多，可能就需要人工强参与去选择抽卡调整提示词。

片中最后的纸船道具是用GPT-image2进行生成。

![GPT-image2-纸船](https://wechat2rss.bestblogs.dev/img-proxy/?k=dce7a015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz906g2pMTIyrXmH0sotTxic1IftZzb0iadF3JNPibW4fTp61qWR9lvZLib4xEq3HN47iby5zKShaPxC7aqQibx5LD4w7icDj4UUUf52D5LI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

解释一下为什么要各个接口来回切，主要因为同样的指令不同的接口给到的图片效果不太一样，文字上 GPT-image2和Nano Banana就生成的比较好，但也不是百分百成功，当一个接口的效果始终达不到预想的时候，就切换接口尝试了。

### 4. 【WorkRally】资产库搭建

**在所有的人物角色形象、主要场景画面、道具画面都确认后，我这里将要不断调用的资产导【WorkRally】的资产中进行统一管理，也方便后续的参考主体的AI动画视频生成。**

![WorkRally资产库](https://wechat2rss.bestblogs.dev/img-proxy/?k=bace52f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz906OKrCMfq1LQ6HViaxFOjsjaMKdpf01EFEvOhjYkdqe2qibPbR7NJ2zMrXlSRCww1f4R71n3DvJFVkheNibp3rcQqqribSS3iaTRc1I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

在创建角色的时候，先用WorkRally生成一段带角色说话的视频，然后将角色的音色导出为WAV格式放到WorkRally的角色资产库中，这样方便之后的主体参考生成视频的角色音色统一。

![参考主体生成角色说话视频](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd7d045b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz906tAZBqibIZ0ClaPvQmj5uhOibnDeSKZib29KrGibTCZGBgekJb9WAicN4n08eX1CE38lQSEd5vCJ2mM5UibVWSSg8gEgYp0QTKUrcS4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![角色音色资产1](https://wechat2rss.bestblogs.dev/img-proxy/?k=f88ff39b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz906TgdbWPsW9Eicxbm3bhWA40cL7gGSWEHK5kV6maunJENc2xy09cpRZR2mIicyFibyoYic88HBJegPm1ozwVdyxGv0Aj7rOvVLn6Ro%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

同理可以把每个角色的资产库都按以上方法搭建好。

![角色音色资产2](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b49a361&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9050T7xDEKv0S4LrqJvZkibw1b6WL1BDCuiaicexoy7g7DibjBlpyE9EV5PPr7jVqCZJE0nLzkaebiavSx7gmAW17JXnVwgR3a2sa7Jo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

为了保障龙舟化龙之后的一致性，这里把龙也当做了一个角色放到了角色资产库中。

![龙角色资产](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb268541&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz9056XqueJciawMd7fLHoBtcls0lfYjzRgKtSmOECFypTtc8sMTicoxUuib4C4rQkNp0yiaubuCEAUdeVha4K7LlwRO5626I9qajNthM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

同时这里也把很多画面中反复出现的道具和场景放到了资产库中，保证道具和场景的一致性。

![道具场景资产1](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cc56923&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz906tDPaqibMvz7TDqryrPMwk6d4lUQyx9P66GjFHr4v3ltRyHicJia23I9JLRZg7JhaZ1QGD5dPHj3SNcfyzUkXBKTW1DmG5yG2J6M%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![道具场景资产2](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6f1c9c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz906phI3eQRHjrC7WTvicbro4BlLeyzh9bxY3CxrYMS914HgfENhz9JnG2LFwNkg76qdhO89aqiaibATWIH5AmQkpTLvj1pO8NPev8Y%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

### 5. 【WorkRally】动画视频生成

当确定好了所有的角色画面、道具画面、场景画面，并在WorkRally中搭建好了资产库后，便开始根据剧本制作每个分镜的动画视频。

**总体上使用的是WorkRally的无限画布，方便将所有的视觉元素和生成结果放到一起进行统一管理查漏补缺。**

**整个项目在WorkRally的无限画布中生成了【788张图和850段视频】。感谢WorkRally的大力支持，太好用了！！！**

![无限画布全貌1](https://wechat2rss.bestblogs.dev/img-proxy/?k=8fce8498&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz905InWkFzPeSmVbXpdxiaZWZiccVhQwX0fCrkmamiamEGAVA08bkYPrKaupu0lwIXJVne8T1awJiaYBtsLT8D0nHafNGMNHWg9DP89U%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![无限画布全貌2](https://wechat2rss.bestblogs.dev/img-proxy/?k=2610a754&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz904WU4SIbeGPlZib7R5l4D6Tw0icTEZP5R7vjiah0Ppxd3Rly4Ktc3yLkXhzP4hCGnib9cTjNy4yvBOAqTqe3np8Dlte6wCkMfyaw9E%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

整体上镜头数量太多了，这里就不一一详述了，这里选几个镜头进行详细的生成演示。想要详细看每个镜头的生成细节的可以直接访问我的无限画布观看。

**【龙舟WorkRally无限画布全工程】👇**

【龙舟】无限画布全工程<https://workrally.qq.com/toolbox/canvas/9m043p8x7sdsztvtqrxv15j>

#### 5.1 WorkRally动画生成演示1 - 化龙

![化龙-无限画布](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ec600df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz904mdnL3HvG9hHBqVNdgh5ibB5SLlGkYPFia0iaibw8ILSvFAM0QMEsiccqstvx8S2UXfCHXeRRrRn90jLvicdABI5ibSjfvVYlKkraooo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

这里先考虑一下整体的动画视频生成策略，AI生成的视频不管什么模型都可能自动配上背景音乐，但是对于长片来说，有了背景音乐在剪辑合成的时候反而很麻烦，**于是在分镜片段生成的过程中，我这里加入了不要背景音乐只要人物说话声音和音效声音的限定。**

那成片中化龙的动画视频桥段是怎么制作的呢，这里一开始的出场桥段是个人是想要一些夸张的形变，富有张力感一点，有一种无数稻子从四面八方汇聚成一个巨龙的感觉。

这里尝试的模型接口就比较多了，可以看到**WorkRally的视频生成模型接口选择非常多**，然后每个接口擅长的点都不太一样，也是**看到标注说Zen-07接口会比较适合打斗动作场景**，于是使用他做了一下首尾帧的变形尝试。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9607a737&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FKVER9adz907mhg6esyFavBxaBvmy4TbGmcfAkLeqFBNicC8wYu9QMysj0C29NwLJdmia4jK1QkRwrG6KlrG9rvPmjNORJL6ibo8YZKeic7xOVEk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

就视频生成结果来看，**虽然视频的形变效果会比较有张力，但是没有声音…**

那如何在保留这个动画视频效果的同时给配上音效呢？并同时在巨龙的头上加上两个主角？

这里尝试了一个小技巧，**将Zen-07生成好的动画视频作为主体参考视频，将WorkRally的模型换成Zen-SD2.0，采用参考主体的方式重新过一遍，就让AI在不改变原有视频动画效果的同时，加上了音效和小细节。**

**![化龙抽卡提示词1](https://wechat2rss.bestblogs.dev/img-proxy/?k=4411e1e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz906xrvSia9ZuiaTyPWKuwsSMzw19pB9wPzplKhiaBAXZ5sL6wOibkxrBwzFQ8nEw7Kq1hSibIZDZCQFHmqXXJSb6wmnzHRAobWfped2U%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)**

**当然目前的效果也无法做到直接用，少不了多抽点卡然后剪辑出可以用的镜头，下面是一些抽卡结果：**

![化龙抽卡提示词3](https://wechat2rss.bestblogs.dev/img-proxy/?k=3484ab66&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907DIB7xMzFAnWNB7SKKrSOwNEBFSibg8E1M7kmzacfftfEDsRmcszBl9hkqTIPNMnlAyZ0ZNThf1xdIqJ83Vzyn0UNeIgjWnIfo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![化龙抽卡提示词5](https://wechat2rss.bestblogs.dev/img-proxy/?k=91ab5e51&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9071RKcySw0o29Sng1r2ib3HKMicvZv6Oo7iaEjuI2Ij3MrkNia5VyYoDtdibQgnc6cR2qhceTy3dhUq2Sb6mfjLKBb2rd6eibTriaLQVw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

当然不能只看选中的片段，AI生成的结果，还是需要不断的调整提示词，比如在生成过程中，AI总是自动给龙加上翅膀，于是总要在提示词中写上不要翅膀的限定词。

以下就是一些AI生成的鬼畜视频👇

![化龙抽卡提示词6](https://wechat2rss.bestblogs.dev/img-proxy/?k=a1f2f9d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905zaRLKq4Mu4Jn1znicgZ91ydQaxGB7NGE2jOJInpwdqpRNjnwADeUJWKXzB4dgAsDp7Gc2n5cJKDs9KiaCOqibG8ks1riaLcH9RnI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

在WorkRally中的不断的抽卡后，才最终剪辑出了成片中的龙舟化龙成片，抽卡次数太多了这里就不一一展开演示了，想要详细看每次抽卡结果的话可以直接访问下面的WorkRally【龙舟】无限画布的全工程共享链接。

![化龙-无限画布抽卡过程](https://wechat2rss.bestblogs.dev/img-proxy/?k=d37704ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz9043PJhlFb7aqqlOiaUziawaCCIf5MYPQ92vRrAbAicg3XWLyZ8hXLWqicEVxy1zYYtp9pwlKdZjjaDicksWpnYiaibFslOesia9Ua7q9ZU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![化龙-无限画布抽卡过程2](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ce0685e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907A3EPj1nwIqAeunAHtBl7htLUQlth2x7f8HibwwiaibrQChmn79icIBpFQYx2fjz9408t5qsuDoSibQJjpt7oSPpZXgNSk83eZSAVk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![化龙-无限画布抽卡过程3](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e9bbd03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904mJ6EN2FPt6NCVGosF0UVY0T2R4HfT8Csjg7fSj6QyItphfZKHot5mvDCsOQSgw44YFybVuDfarYX8qBnG5LJeEKLeBJUcklA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**【龙舟WorkRally无限画布全工程】👇**

🔗 【龙舟】无限画布全工程<https://workrally.qq.com/toolbox/canvas/9m043p8x7sdsztvtqrxv15j>

#### 5.2 WorkRally动画生成演示2 - 龙消散

巨龙消散也是变片一个比较重要的桥段，角色和巨龙的交互，巨龙化作无数稻子消散出现手工龙舟，角色抓住手工龙舟下落，**想想怎么给AI描述这个情节就有点头大，那下面来看看具体的描述内容。**

**![化龙-无限画布抽卡过程4](https://wechat2rss.bestblogs.dev/img-proxy/?k=475e95e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz904QH6MzPBeqicFZ46A0ITHWQ4jQX5ia0DEHl9N8FwDl3yzPNxhXBjfXjeA4JsKIwZSudfKJpPEYvk0WSP84N9KWwtibmrKJ2kx7b4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)**

![龙消散-描述提示词1](https://wechat2rss.bestblogs.dev/img-proxy/?k=383a861b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907BbWCsgeibVjNWd7sDicUoOkEU9TU46QyXvOicNyVL97BkV9VyeeqdTFD8Z4sFxLXnXjV3hPqUrNakHzrd3pb21IfWKWzrj43PrI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![龙消散-描述提示词2](https://wechat2rss.bestblogs.dev/img-proxy/?k=553f66fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz9048sTMrQfpWPUkFzyVjPR89kPqbibTicnZwNsXXqB9qTZdam1MBw1dZEoUOxWibCdRTEBofrRqbRVicDMD5CpYJzHzv4UnCukRHKFM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

成功总不是一蹴而就的，就像AI动画需要不断的抽卡，可以看到抽卡结果有时候角色和龙的位置不对了，有时候手工龙舟的结构不一致了，角色眼泪乱飚了，都需要不断优化提示词去进行微调。

#### 5.3 WorkRally动画生成演示3 - 稻田海

这里想要的动画是纸船在水稻组成的海浪中乘风破浪，然后镜头推进展示在麦浪中的片名【龙舟】这里的工作流也主要是主体参考，使用Venus的image-2和 Nano Banana进行关键画面的生成。

![稻田海-关键画面1](https://wechat2rss.bestblogs.dev/img-proxy/?k=0aa06d9f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904RibW6PFm7dXyGNqxyVkRRO91gAX0KQExju8rsn9DopXkdDyu3Mn3AiaV38ZS1dvFKpSnKyQxicdYTQMsmHb2tg5M1SHsbOvY04M%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![稻田海-关键画面2](https://wechat2rss.bestblogs.dev/img-proxy/?k=775897a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz907XXE5hhpegMhVUOy9hOvbJeLaqRIJiaBZ21Q71tRwZRo6TibPWTsHibic23OUod67w09iaAOYQMaxcIbAs4sGYibnJbyVMY1icFPUPrU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

完成了关键画面的生成，然后再使用WorkRally进行画面视频生成。

![稻田海-视频提示词1](https://wechat2rss.bestblogs.dev/img-proxy/?k=25d22ba4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907mwZW997InQQkkkKHu7I04Fuiao74RYGL4bfoTa1CQm4czBMS5GqX8ol2YppDibsMb2x7ZF06icqXJltMT7JqHGXE86wP8vbt1XM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

### 6. 【龙舟WorkRally无限画布全工程】

[【龙舟】](https://workrally.qq.com/toolbox/canvas/9m043p8x7sdsztvtqrxv15j)想要查看每个分镜制作具体细节的可以直接访问**龙舟的WorkRally无限画布全工程。**

![无限画布-素材](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2b35823&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904UkHdibH0X9bOv4TPdicXDW7D33S3Ys9GhdGibbWVmLka6ChKORHktQktFKBKic8oDCq5c4B3IJUmZjiasfwayl3PNzCcVrjXPImnc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![无限画布-全工程](https://wechat2rss.bestblogs.dev/img-proxy/?k=13148d43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz905icTuanBeS0oHA92uCoQce8oQxXQQSghw666pV82U4hjuptS5Pxg16amvHicqtNY4JCU6uWicbbpQUJ35ItdwwgafWzkshicBTuJM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**【龙舟WorkRally无限画布全工程】👇**

🔗 【龙舟】无限画布全工程<https://workrally.qq.com/toolbox/canvas/9m043p8x7sdsztvtqrxv15j>

想要查看每个分镜制作具体细节的可以直接访问**龙舟的WorkRally无限画布全工程。**

### 7. 原创【配乐】AI制作生成

龙舟全片的配乐一共用Suno生成了9首，其中3首主题曲用的同一套歌词，6首电影情节的纯音乐配乐。

**主题曲歌词上这里将整个剧本的文字内容上传给到元宝，然后让元宝根据剧本的内容，生成贴合故事的歌词：**

**这是一首为你量身定制的主题曲。**

去掉了宏大的管弦乐，只留下一架老旧的立式钢琴。没有押韵的执念，像是在聊天，又像是在叹气。歌词里全是剧本里那些琐碎的小事：绿舌头雪糕、粘手的米粒、生锈的水龙头。这种"淡淡的忧伤"来自于——我们当时以为那是全世界，后来发现那只是一下午的时光。

**主题曲：《还没做好的龙》**

**演唱**：清澈的少年音（介于童声和成人之间）　

**伴奏**：单薄钢琴（不加混响，像在空荡荡的教室弹奏）　

**风格**：民谣叙事 / 治愈系忧伤

**【歌词】**

(Intro)（钢琴慢悠悠地响起，几个单音，像水滴落在讲台上）

(Verse 1) 放学铃 响过了　凳子 翻在 课桌上　你递给我 半根 绿舌头　说是 最后一支 奖励

(Verse 2) 那天下午 太阳 特别长　我们 躲在 角落里 忙　废纸壳 折的船 有点晃　你说 加上稻子 就不慌

(Chorus) 你拧上 那个 生锈的 水龙头　非说 那是 一条 活着的 龙　我笑得 趴在 地上 喘不过气　没敢说 其实 它长得 挺滑稽

(Verse 3) 手上 沾满了 黏糊糊的 胶水　那是 还没成型 的 夏天味　十块钱 的车票 好像 也不贵　只要 赢下 这场 比赛 就能 看见

(Bridge) 雪糕 化得 太快 还没 舔几口　龙舟 做得 太慢 还没 长出 头　那时候 我们 都不知道　有些 约定 其实 比纸 还薄

(Chorus) 你跳起来 把橡皮鸭 按在船头　嘎的一声 吓退了 窗外的 牛　你说 这就叫 乘风破浪　我说 这就叫 异想天开 的 朋友

(Outro) 后来 那个水龙头 生锈得更厉害　后来 我再也没 吃过 那么甜的 冰　只有 那个 雪花球　还在 课桌上 孤零零地 转

(钢琴最后一个音 轻轻落下)（音效：风吹动破旧窗帘的 沙沙声）

**🎹 制作与演唱笔记**

1. **钢琴触键：要弹得"笨"一点。不要有太多技巧，就像一个小学生在音乐课上弹练习曲，左右手配合得不是很紧密，中间有空隙。左手甚至可以不弹和弦，只弹单音的根音（Do - So - Do - So）。**
2. **歌词的通俗感：特意用了"绿舌头"、"滑稽"、"异想天开"这些词，不是为了押韵，是为了真实。"凳子翻在课桌上"是剧本里的空镜，也是无数人童年的共同记忆。"有些约定其实比纸还薄"是全曲最扎心的一句，要唱得最平静，仿佛在陈述一个事实。**

这首歌不需要惊艳，只需要耐听，像那个下午的夕阳一样，照在身上，有点暖，也有点凉。

然后将元宝中修改微调的内容复制到suno里面进行不断的调整提示词和抽卡。

![Suno-提示词](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f7e8694&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904hEBajRjGMsrUwGDgZtejQ4UyIjibWdMzrf561Z3cBBNxwqvsJMXlWia7Nf1SZibgX004dTI0ibRpTfgibBW69v76ibjEImVYTjKrJc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Suno-歌词界面1](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd009897&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz907NxZ6oIa9yZaARpiciccU1zRia1gicVuYric97h83YvgDPyqRdL5vZAvrHgPJ5cDWYgDmnSdiaPTtBibdtg6mWs0TDEViaCfz9ic1ZtzKc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Suno-歌词界面2](https://wechat2rss.bestblogs.dev/img-proxy/?k=34cbcfd7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904F8N7OOESzAepxFhCOTf2fp5erCiciap9WfDfyibcC4ssePwKn47xBJBU2iaNFRboSSxD1P4TCeppvwn04q3LygVdOXAdDZW1yh5U%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Suno-歌曲列表](https://wechat2rss.bestblogs.dev/img-proxy/?k=e23ab0b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz904OzFJyahG1dRLLnibwoSIebY9vib3JaQVOvMeq0cV0yp0F6MxapfD90xt6uK5icZofrTjPLu4fPicl73171Sp55pMKgZySZibR2HXU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**【龙舟】AI主题曲**

一些故事桥段的纯音乐，我这里是自己手写了点提示词，个人比较喜欢女高音的吟唱声音，就在提示词里加了很多女高音吟唱的元素。

![Suno-纯音乐提示词](https://wechat2rss.bestblogs.dev/img-proxy/?k=1bb271de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904xtUba9CE4U07rOW9TGspZOTIYwcZWn4Diczv0O9dWE6XUCFUcia0GUU3Nn6XiaibwI64S7hvBX3NOZmWSwa3kfJLHeMnWgQIH6nU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![Suno-曲目信息](https://wechat2rss.bestblogs.dev/img-proxy/?k=84fa9e78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905ehYibxzPymxticVYRJ6VoicRmiaJ2BicMUyfNZB4wco7D2UFXDTjv1qOWYcu5xXosx6860Hz60dfCyPLRcKL9f7bVBXXaXAaoY1do%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

然后就是上传到QQ音乐做了个电影原声带专辑。

**[QQ音乐 - 龙舟电影原声带 - 专辑。](https://c6.y.qq.com/base/fcgi-bin/u?__=83vheQMJMHfG)**

### 8. 【海报等宣发物料】AI制作生成

海报这里的AI生成主要是用了一些成片中的关键帧和关键道具做了一个混合参考生成。

![海报-提示词](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1a4188a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904xJjnLmI9ucx1aibAAiaMibfeKK9whVb1QkupicPctaNd7nTdWVJ2OGl7wgtibob267zSLSCXVJygKWHIibMcZe7LdsRoNNUI0uDhw0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![海报-混合参考1](https://wechat2rss.bestblogs.dev/img-proxy/?k=23a8bd1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz904EtHrJWKwqB4aiblHxS346UYwDjXr77FqFUctPF3bx8toVtRicY9Y3ofR3CRYyGvEu6f7PvHd3hgbsupuck5q7RpOAhMBtUJnnA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![海报-混合参考2](https://wechat2rss.bestblogs.dev/img-proxy/?k=52022659&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FKVER9adz90765fw7K6lOzfHUs3dG0yDlwOkChqKTrQhYDAVPBJ8poeoyyUbfC7sPibibvkutn4nxK1cTuA7QyiaBuOZKqGwa1HSY6SghIj6d9M%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

当然少不了优化提示词和抽卡。。。

定好基础的横版海报，也顺手生成了竖版海报和带透明通道的名字图片。

![海报成品](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac4fe2d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz905D85DrBaCYIWEDRNkaoicoaXEkxkqia1I1hRFnBOvchgXZLf0Tbfzfqz7Yh8XBaxyPdribeibqHZ0RRS5yI1Pahicm6q9bdqCu5ryY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

## 最后：希望我们都能好好告别

**和小鹏最后的微信聊天界面停在了**

**他说："这次来北京出差太赶了，下次回重庆我们再好好聚"**

**我说："好的，那下次来北京再请你吃饭"**

这次AI漫剧大赛，希望能使用AI补上我们没来得及的告别吧。

![结尾](https://wechat2rss.bestblogs.dev/img-proxy/?k=86dcf383&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FKVER9adz907nZkBXb8FyIiciafN2PVBE5bXGPAugDSTZV4uMpj8LH6ucDkicKXr5rcHUuKNwjZJ9kDkk5X8ibNla0KepdoQHd4cb8tNxjl0gP5s%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14e00c6f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fj3gficicyOvasVeMDmWoZ2zyN8iaSc6XWYjZ7Hx6Udjjk2BGLzC9ahJq7ibxDd1RGA0c9NYZc1husEsvb3tY4FcWPQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4721ebd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj3gficicyOvasVeMDmWoZ2zyN8iaSc6XWYj5q5PQEOc5ibURPb03vnRibrxC3UR8xzdyATfiawTYRV2vJvBnAIcE1FeQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6d0954dd&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYwMjI2MA%3D%3D%26mid%3D2649804711%26idx%3D1%26sn%3D1add203ae7aaa06235a346eb6ee940e2)
