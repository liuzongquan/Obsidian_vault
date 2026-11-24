---
title: "商汤开源SenseNova U1.6 ：8B 统一图像理解与生成，引入原生图像自修正"
source: "魔搭ModelScope社区"
category: "综合"
score: 84
published: "2026-11-24T12:36:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516087&idx=1&sn=d5091c5251ca3a0b687cce561e9fddd4"
tags: ["SenseNova U1.6", "8B参数", "图像自修正"]
---

# 商汤开源SenseNova U1.6 ：8B 统一图像理解与生成，引入原生图像自修正

商汤开源8B统一图像理解与生成模型SenseNova U1.6，引入原生图像自修正，UltraTextBench得分升至92.28。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516087&idx=1&sn=d5091c5251ca3a0b687cce561e9fddd4)

## 内容

魔搭ModelScope社区 2026-11-24 12:36 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd201adb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQ42qZibIGHAoibpya8qOLsY8PRAYHvJAjxfvs6QwtD25DvICpmqgoeVQaicLx9o6SdtlkkA3CibpJMPOOuvcT6L3gjkrFJMmS7wrs%2F0%3Fwx_fmt%3Djpeg)

商汤开源SenseNova U1.6统一图像模型，8B参数实现理解与生成一体化，并首次引入原生图像自修正功能，显著提升人像光影、插画笔触及文字海报的生成质量。

商汤日日新团队正式开源 SenseNova U1.6。U1.6 延续了 U 系列将图像理解与生成统一在同一个模型中的设计，进一步改善人像光影、插画笔触和海报版式，并首次为该系列的 8B 开源模型引入原生图像自修正。

开启后，模型会对照原始提示检查首稿，针对发现的错字、乱码或拼写错误生成修正版。  
在内部用户评测中，U1.6 Lite 的美学得分比 U1.5 Lite 高约10%。在 UltraTextBench 密集信息图测试中，U1.6 Lite 的得分从单次生成的 86.04 升至开启自修正后的 92.28，相对提升 约 7%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e865ae0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fia2awwZLWFZT7tyPI2NQa248SMtgOCOmib5MbThCnFQRjjic6FfQ6X0qWBaDsu0LDlLbpGvH4ibLwwKhMRTqaaDIS1ah84wJYAMpicaE1HFgklM8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

本次开源包括4个版本：

* SenseNova-U1.6-8B-MoT 模型是原始 BF16 分片权重
* Native 版本提供合并后的 BF16 权重及 FP8、INT8 量化版本
* GGUF 提供 Q4\_0、Q6\_K、Q8\_0 量化权重
* LoRAs 则提供 4 步、8 步采样的加速适配。

开发者可通过 GitHub 获取项目代码，使用 ComfyUI 配套资源搭建工作流，也可在 SenseNova Studio 在线体验。

开源地址：

* **ModelScope：<https://www.modelscope.cn/collections/SenseNova/SenseNova-U16>**
* **Comfy：**

  **<https://modelscope.cn/models/Comfy-Org/SenseNova-U1>**
* **SenseNova Studio：**

  **<https://unify.light-ai.top/home?model=u16-lite>**
* **Github：**

  **<https://github.com/OpenSenseNova/SenseNova-U1>**

**01**

****更细致的美学反馈****

人像与写实图像看重真实感、质感与光影，艺术创作强调创意与风格，信息图则要兼顾文字与布局。SenseNova U1.6 针对不同内容训练美学模型，为各类图像提供有针对性的训练反馈。  
在文字生成上，U1.6 加强了透视文字和艺术字等复杂表达，并引入面向文字与布局的信息图美学模型，在提升文字准确性的同时兼顾字体表现力、空间透视与版面效果。

### 「 人像 ：把氛围感"拍"进一张图 」

人像创作的核心是真实感、质感与光影。SenseNova U1.6 对“相机语言”的理解更进一步：动态模糊的速度感、胶片颗粒与复古色调、不同相机的镜头质感，都能通过一句提示词直接调用。  
**从复古胶片到经典相机风格，数十种胶片质感随心选择**。

### 影像摄影风格

|  |  |
| --- | --- |
| 原文配图 2 | 原文配图 3 |

### 复古/电影胶片风

|  |  |
| --- | --- |
| 原文配图 4 | 原文配图 5 |

### 光影与动态模糊

![原文配图 6](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d9dfa19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZR0sxb14tTckoqMEKaCz0cQnhlwLzgJ9SA1G48bAaXmbQ9J5h5ic4KYYHuxP67JuumpG6X6vGnZTu23dP7ibOsWYCNAf23ImlgWY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![原文配图 7](https://wechat2rss.bestblogs.dev/img-proxy/?k=bbf7d3e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSM0k0hyibWRcPah0iaWjiamtYcrs5icYwWYU3s7Vq3Gw58y3Q3BRiawl4NL76M8iaVEIvg1Zic9yFA1wy7yZFsQ4nHzibjGicmic0bXA1CA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![原文配图 8](https://wechat2rss.bestblogs.dev/img-proxy/?k=6cd72301&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSb9DFV8TbVyB1khKibcEMDPlRERaEV4Hgp3huIaiaicRiaiawoPYLlNhrO3G5vL42Dic94LDBW9NyqicyZTYP41dkRRe1PgU7hwLo8Qc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![原文配图 9](https://wechat2rss.bestblogs.dev/img-proxy/?k=5aabdd91&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZStXy1moyKFT8nhtDmBBo7aeQ71RhIrgw1z3TwsibPVHpI39IPYKnWOomgguP2ukX8Tb2mhbzwTdysic3FcXQt5Z4Hkcn289w2I8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

左右滑动查看更多

### 创意镜头：鱼眼、超广角、低机位

![原文配图 10](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e2df581&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZR68L4ia4uXBMQpN0kWAEgs6H5C1slZVPpo3SIxAmCPkkHOYSlsQH0yRb8zIRNc0KhKibRUrrBnY4RzbEKYrgRcIPH4iajSGmmcfs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![原文配图 11](https://wechat2rss.bestblogs.dev/img-proxy/?k=a1281ee4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZShxibreTb3aDxKk75BVMzfpibGLZuDyPClnvvNM8qKibqDEXPFYoVz4PKHeqWb3PJkvzr5o23pcwfkoaajwKyXr3fXuGnA98bsdU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![原文配图 12](https://wechat2rss.bestblogs.dev/img-proxy/?k=63a6cad5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQZnWYPaDnunCDsddaRHwnAoTIdibCy2Z8In4QUau5dRYs6TtA0A9iafoZ0ibDiaIF8gEqhwbibU8YTjb8vdSxCoRSbGfEdzYibDaPKk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![原文配图 13](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1e66f9a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZReIQrhncf1kVsx8icFUspILPI0uCfMc3TnLAfw267icAbVc3icJVA0TMwoGqBAxjA9JDusyYrqftr2oy4WZibH6lcbOu72ucEcOjY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

左右滑动查看更多

### 超现实风格

|  |  |
| --- | --- |
| 原文配图 14 | 原文配图 15 |

### 时尚潮流

|  |  |
| --- | --- |
| 原文配图 16 | 原文配图 17 |

### 微距摄影风

|  |  |
| --- | --- |
| 原文配图 18 | 原文配图 19 |

### 新中式胶片摄影

|  |  |
| --- | --- |
| 原文配图 20 | 原文配图 21 |

### 「 插画：笔触即风格 」

插画的生命力在于创意与风格。SenseNova U1.6 在笔触层面的进步尤为明显：灵感类、抽象类插画画风更灵动，毛毡风等材质感风格质感细腻，画面分割与构图也更大胆多样。同一主题换一种画风描述，便能得到截然不同的视觉语言。

### 国风

![原文配图 22](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8d6009f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZReJsTOk6gbY3oS67uC9tQ19sRmT9ic53TdANTsEGs48DmGKybhaJ9BChHqYrtQqsicETX4rH0aicMVWbNVqpibSO9zsL7YiaM1wP1o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Prompt：

一幅具有厚涂质感的数字概念艺术插画，采用仰视的纵向透视构图。画面展现了一条狭窄且陡峭的青石板阶梯，向画面深处上方延伸。阶梯两侧是高耸入云的朱红色宫墙，墙面在阳光下呈现出鲜艳的橙红色调，而在阴影中则转为深沉的暗红与青灰色。  
右侧墙壁被明亮的暖黄色阳光照亮，光影界限分明，投射出清晰的几何阴影。左侧墙壁及大部分阶梯处于背光阴影中，色调偏冷青。画面上方可见交错的传统中式建筑屋檐，瓦片呈青灰色，檐角起翘。大量金黄与褐色的秋季树叶从墙头垂下或飘散在空中，左侧前景有大片虚化的深色枝叶作为遮挡，增加了画面的层次感与景深。  
在阶梯中央，一个微小的人物骑着一匹深褐色的马，正背对观众缓缓向上攀登。人物身着深色古装，似乎戴着斗笠，马匹体态健硕，毛随风微动。整体笔触粗犷豪放，色彩以朱红、石、土黄和青灰为主，营造出一种古朴、静谧且略带苍凉的秋日氛围，光线温暖而富有戏剧性。

### 水墨

![原文配图 23](https://wechat2rss.bestblogs.dev/img-proxy/?k=49a5f30b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRaEg9qvlZM7pX2YwO8Ru7BdYdkc7hicBwVJ4OykrNK5sH4JlQWkicNvb0e0RZ6MsHl6N5JD3oY4tmP3nCFjBwPtOCia9Z1pE1vNA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)  
Prompt：

一幅横向宽幅的数字绘画插画，展现国风武侠意境。画面左侧站立着一位女性剑客，她头戴宽大的竹编斗笠，帽檐下垂着半透明的薄纱，黑色的长发在风中剧烈地向后飞扬，几缕发丝拂过脸颊。  
她身穿朱红色的交领古装长袍，外披一件深橄榄绿色的衣式披肩，披肩下摆呈细密的流苏状。她身体微侧，面朝右方，眼神平静地望向远方，双手在胸前交叉，右手紧紧握住背后斜背的长剑剑柄。画面右侧及背景是广阔的青绿色海面与灰白色的天空，多只黑白相间的海鸥在空中翱翔。  
前景右侧有一只巨大的海鸥正展翅掠过，姿态生动清晰，翅膀细节锐利；远处还有若干较小的海鸥剪影。左下角有深褐色的岩石局部作为前景遮挡。整体画风兼具水墨的写意与数字厚涂的质感，笔触潇洒，色彩以青绿、灰白为主，人物的红衣作为视觉中心，光线柔和漫射，营造出苍茫辽阔且宁静的氛围。

### 壁画/版画

![原文配图 24](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8f57d37&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTLDuL8jndtHSGPwOSd6fVTiaptXqORE0ctVkISNib3aAoPMupB35Kzd7GZFUG472yibR8vHz1emiaWS2shByvo4EHceRGSVq2uibZU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Prompt：

东方古典风景插画，巨大的淡黄满月照着青绿山峦和红柱蓝瓦楼阁，祥云、松树与瀑布穿插其间，细腻工笔线条结合版画颗粒，色彩典雅。

### 渐变颗粒/弥散风渐变插画

|  |  |
| --- | --- |
| 原文配图 25 | 原文配图 26 |

### 模糊光效

|  |  |
| --- | --- |
| 原文配图 27 | 原文配图 28 |

### 厚涂/油画

![原文配图 29](https://wechat2rss.bestblogs.dev/img-proxy/?k=93fb515f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQYdeeXf5lkKmFY5OibD4DfS7OfgS3avzFBCXb8Tewz5s71pwIJqDyb3VabLt7bEasRIfChJywNcmqic8dBU8W3vHX8Y3KTLYR60%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![原文配图 30](https://wechat2rss.bestblogs.dev/img-proxy/?k=5fb89566&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZS1BibvfzdIMnhvqeOs6DcvypPI2HKksfTzpeg0uqOv6p1M86MyZPe7m4iaHj05Wq6ZWJTJ2evNx51H4TVwRmrH6ldAszKZc0xhk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![原文配图 31](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f88463f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTotb2Kb1hWDwyXQG4GQImytLicmLoj1qCcicXnIUjc39CK4ic49jVZ2H4icrON8h7H3VmibChNMuZWw554ibaavUGMUlkicyIxBDTcXs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

左右滑动查看更多

### 手绘/蜡笔质感/彩铅

![原文配图 32](https://wechat2rss.bestblogs.dev/img-proxy/?k=9cf8264a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSyKpicZIV0HDcjYHrRou71q3BNCqk0fNT6ollqp2b0gGWC869KKS2kPprUEibM9nsWQ9SjFSX9zngxINaoeVnEcqFiaLxYEYiaTzM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![原文配图 33](https://wechat2rss.bestblogs.dev/img-proxy/?k=880d842e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSD4eQicCynB0FD79CenD042NywwUveQuBeOYnnvEWuHv2Nk61RH9ZG8oMlvbBj22e3O8It32tfTV12qDXJWiboyTq78OJ7sAWVo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![原文配图 34](https://wechat2rss.bestblogs.dev/img-proxy/?k=5aafcd6d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQb35U20kKIEdZLGFNAFFEhXAO3U6icYbM0zSbU5wVQk3TIXsnoB6FKqw5ZXu3CkdhBU7HiaUDxK7sMJnMGmXnX9iaIdoQsVfSQn4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

左右滑动查看更多

### 超现实风格

|  |  |
| --- | --- |
| 原文配图 35 | 原文配图 36 |

### 概念插画/抽象

|  |  |
| --- | --- |
| 原文配图 37 | 原文配图 38 |

### 「 创意海报：一次出图，字准、有设计感 」

中低密度信息图是日常使用频率最高的创作场景之一。SenseNova U1.6 支持一次出图完成图文结合的海报：文字准确、版面有设计感，还能驾驭艺术字、非常规字形与手写体，把“字”本身变成画面的创意元素。  
这对活动海报、社交媒体封面的创作者尤其友好。

![原文配图 39](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f7eff8e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZRJpLPiaTfsSqH0Weiana5ccWgjWvtoJjWahgdvSaib4DvY3kHCLtxia4H6cwJkFRjhhQfCMATmrU3c0iahrD6vwR4Gp2qZf0Nc5zEI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Tasty ideas

![原文配图 40](https://wechat2rss.bestblogs.dev/img-proxy/?k=56ddbb79&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTqRYCQEQuKjXekMhicNjjrsB4JoVzUzOzYd1eYwUrq92kjf9J1bf2ia1zhe5Y07aV9ANpLmsMJ5ndS5YIeyLVrQIE8C28Aiad394%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

BREAD/FESTIVAL

![原文配图 41](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6a42241&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQCqpP3WhkbXn4uxwKib5Rx2H4FqY2ONJN7Trib0A3eib4icX7KXaMtPECWfyWcbwZmqs9Lmpp0Zw7QK0ic4C26ILXBpX5Phia1693QY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

火鍋沸騰啦！

![原文配图 42](https://wechat2rss.bestblogs.dev/img-proxy/?k=97be80c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZREdmKgfrZZuamflvQXtr4dQliak4tiabeROe4BdEAmia9JILDuLT8ic6iaTOrkX26Z4ur87ZTwY6qljUWZDNPaCw4Ku8qJYylGdlZA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

夏日灵感海报

![原文配图 43](https://wechat2rss.bestblogs.dev/img-proxy/?k=d93ad9d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTOFb6biamsrGRelPJKrsUQnmDXI4yMP7Ih9ibz46czrplPYZcCerFQuL5Xa08ic28JQtgbz5Oia9iarVx2iaApr3GL7qxDaTelGmS3A%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

生活悦然而上

![原文配图 44](https://wechat2rss.bestblogs.dev/img-proxy/?k=0bd5a836&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSJJONpnLBsUYlfJfaaggXCEiado7JYI7vL1RLaZQ9kPiaP7XvPDJalib1vawzUiaaQBlPZR9mr8rviblobiazNyTCibR2q7ufEQptIGg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

DREAM

![原文配图 45](https://wechat2rss.bestblogs.dev/img-proxy/?k=e681ca19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTFBoFAL2gSdngTzdyWibGQ9sc93t2cfPkB203nU88HLRUOb4AN7YIBplQ4x1wHqC9mbTYUunibgATkfnuCPBfTJ2z4PnKMkwmxE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

上海暮色发光人影

![原文配图 46](https://wechat2rss.bestblogs.dev/img-proxy/?k=6310cb9b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZSmLeDwxxib8xfXLxg4fw9Jw74a6MXWvmAFYgASicWJ9GTBzyXald3Iibibx4HLEH0BwaGIIPahOsicq3mnMLGtrd3c5InYicaaDxBMA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

乐队首演

![原文配图 47](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0b28b5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSZk2UXkIaWL6ia39pQqnIsUnWuicWwupMyrO0iaZ8U7K5YxhjtuTVVicJwwUQIuiaGIpVnN3vtKIKvaa6IOD1uX1eDibDCSHWCibxfibU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

活动宣传海报

**02**

**把“生成—检查—修改”融入同一次创作**

继 SenseNova U1 Pro 展示 Agentic Generation Loop 后，U1.6 将这一流程融入模型自身的信息图生成能力。开启自修正后，模型先生成首稿，再对照原始提示检查画面，针对文字模糊、错字乱码、英文拼写错误或编号错乱提出修改意见，最后结合原始提示与首稿生成修正版。  
自修正训练针对信息图，发布团队也在部分非信息图场景中观察到了泛化表现。

### 设计简洁的商务宣传海报

|  |  |
| --- | --- |
| 修改前 | 修改后 |
|  |  |
| 细节对比 | |
|  | |

### Prompt：

### 这是一张设计简洁的商务宣传海报，背景为浅米色，主要视觉元素由巨大的黑色无衬线字体构成。海报顶部占据主导地位的是三个垂直排列的英文单词：“LEARN,”、“ENGAGE,”和“GROW”，字体极粗且巨大。 在“ENGAGE,”右侧上方，有较小的文字写着“Join Our Exclusive Webinar for Business Leaders”（加入我们要为商业领袖举办的独家网络研讨会），下方留有占位符文本“YOUR NAME”以及“Founder and CEO of Your Institution”。 在“ENGAGE,”左侧列出了三个项目符号点：“Interactive Q&A Sessions.”、“Learn from Industry Experts.”和“Real-World Case Studies.”。 海报中部偏左有两个黑色的椭圆形几何图形。中间区域显示了活动时间“TIME: 10:00 AM - 12:00 PM”和形式“ONLINE”。下方是醒目的日期“MAY 15, 2030”。 日期右侧是一张黑白小照片，显示一名穿西装的男子和一名穿职业装的女子正在握手。右下角有一个二维码，上方标有“REGISTER AT:”。底部左侧是大号字体的号召性用语“RESERVE YOUR SPOT TODAY!” ，旁边有两行较小的说明文字：“Empower Your Leadership Skills. Navigate Uncertainty with Confidence and Clarity”和“Gain Actionable Insights to Lead Effectively During Crisis”。 整体排版现代、专业，对比度高。

**03**

****扩大多专家、多奖励 强化学习的训练规模****

在后训练阶段，SenseNova U1.6 沿用 SenseNova U1.5 的多专家、多奖励强化学习范式，结合美学奖励模型与图文交错自修正能力，引入更多面向不同内容与能力方向的专家，并为每位专家配置多种奖励，让训练兼顾各类图像内容的质量要求。  
最终，通过 MOPD（multi-expert on-policy distillation）把不同专家的优势汇集到统一模型，提升多类生成任务的整体表现。既保持对不同创作风格的敏感度，又能在单一模型内稳定输出。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9296e64b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRDkko6As8sbVHCU64Ksbhdia0AuIDx5TmJicbvEWETfibdZWpJSKFzmePRkJoB1ReKC2v65x9P4NSdgiaSJBo1QsT5TlqW1U5U4Hc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**04**

******本地部署与推理******

SenseNova-U1.6-8B-MoT 支持通过官方 Python 脚本和 ComfyUI 运行文生图、图像编辑与自校正。

### 下载模型

安装魔搭下载工具，并下载 BF16 基础权重。后续文生图、图像编辑和自校正示例均使用这套权重。

pip install modelscope

modelscope download --model SenseNova/SenseNova-U1.6-8B-MoT \

  --local-dir SenseNova/SenseNova-U1.6-8B-MoT

### Python 本地推理

安装 `uv` 后，拉取官方代码并创建推理环境。

git clone <https://github.com/OpenSenseNova/SenseNova-U1.git>

cd SenseNova-U1

uv sync --locked

source .venv/bin/activate

**文生图**。生成一张 1024 × 1024 的图片，保存为 `t2i.png`。

python examples/t2i/inference.py \

  --model\_path SenseNova/SenseNova-U1.6-8B-MoT \

  --prompt "一张双色爵士音乐会海报，标题为 MIDNIGHT JAZZ。" \

  --width 1024 --height 1024 --num\_steps 50 --seed 42 \

  --device cuda --dtype bfloat16 --vram\_mode balanced \

  --output t2i.png

**图像编辑**。将待编辑图片保存为仓库根目录下的 `image.jpg`，输出为 `edited.png`。

python examples/editing/inference.py \

  --model\_path SenseNova/SenseNova-U1.6-8B-MoT \

  --image image.jpg \

  --prompt "将背景换成浅蓝色，保留主体、构图和光线。" \

  --output edited.png

**自校正**。模型先生成图片，再按提示词检查并修订，结果写入 `outputs/self-correction/`。

python examples/interleave/self\_correction.py \

  --model\_path SenseNova/SenseNova-U1.6-8B-MoT \

  --prompt "设计一张音乐会海报，标题准确写为 MIDNIGHT JAZZ，日期为 MAY 12。" \

  --output\_dir outputs/self-correction

### 量化权重与 LoRA 加速

**Native 权重**按需选择。以下命令下载 FP8 权重及配套文件，切换 INT8 时将 `NATIVE_NAME` 改为 `SenseNova-U1.6-INT8-ConvRot-W8A8`，切换单文件 BF16 时改为 `SenseNova-U1.6-BF16`。

NATIVE\_DIR="SenseNova/SenseNova-U1.6-8B-MoT-Native"

NATIVE\_NAME=SenseNova-U1.6-FP8-E4M3FN-W8A8

modelscope download --model SenseNova/SenseNova-U1.6-8B-MoT-Native \

  --local-dir "$NATIVE\_DIR" \

  --include "$NATIVE\_NAME.safetensors" "$NATIVE\_NAME.quantization\_config.json" \

  config.json tokenizer\_config.json vocab.json merges.txt \

  special\_tokens\_map.json added\_tokens.json

运行上面的文生图命令时，将 `--model_path` 改为 `"$NATIVE_DIR/$NATIVE_NAME.safetensors"`。FP8 和 INT8 均需将 `--vram_mode` 改为 `full`。  
**GGUF 权重**提供 Q4\_0、Q6\_K 和 Q8\_0，按需下载一种。以下示例使用 Q4\_0。

GGUF\_DIR="SenseNova/SenseNova-U1.6-8B-MoT-GGUF"

GGUF\_FILE=SenseNova-U1.6-8B-MoT-Q4\_0.gguf

modelscope download --model SenseNova/SenseNova-U1.6-8B-MoT-GGUF \

  --local-dir "$GGUF\_DIR" \

  --include "$GGUF\_FILE" config.json tokenizer\_config.json vocab.json \

  merges.txt special\_tokens\_map.json added\_tokens.json

uv sync --locked --extra gguf

运行文生图命令时，将 `--model_path` 改为 `"$GGUF_DIR/$GGUF_FILE"`，并加上 `--model_format gguf`。  
**LoRA 加速**使用 BF16 基础权重，叠加 4 步或 8 步适配器。以下示例下载 Python 版 8 步 LoRA。

LORA\_DIR="SenseNova/SenseNova-U1.6-8B-MoT-LoRAs"

LORA\_FILE=SenseNova-U1.6-8B-MoT-LoRA-8step-v1.0.safetensors

modelscope download --model SenseNova/SenseNova-U1.6-8B-MoT-LoRAs \

  --local-dir "$LORA\_DIR" --include "$LORA\_FILE"

运行文生图命令时加上 `--lora_path "$LORA_DIR/$LORA_FILE"`，并将 `--num_steps` 改为 `8`。使用 4 步版时，将文件名中的 `8step` 改为 `4step`，步数改为 `4`。

点击阅读原文，即可跳转模型合集~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://www.modelscope.cn/collections/SenseNova/SenseNova-U16)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=86c6264b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516087%26idx%3D1%26sn%3Dd5091c5251ca3a0b687cce561e9fddd4)
