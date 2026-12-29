# 风的笔迹 · Written in Wind

**[播放中文旁白版 ↗](https://ma-jt.github.io/written-in-wind/)**　·　[听无旁白原版](https://ma-jt.github.io/written-in-wind/?version=original)　·　**[亲手画风 ↗](https://ma-jt.github.io/written-in-wind/wind.html)**　·　[全部下载](https://github.com/Ma-Jt/written-in-wind/releases/tag/v1.0.0)

[![如果风能留下笔迹，会是什么样子？点击播放 54 秒短片](docs/cover.jpg)](https://ma-jt.github.io/written-in-wind/)

> 你说，风要是会写字，会怎么落笔？

我请 Codex 画一阵能用指尖拨动的风。第一次试的时候，按住鼠标画个圈，近两万道风丝就跟着卷起来。可手一松，漩涡也跟着停了。

我又问它，能不能让风再转两秒？

## 同一笔，画两遍

| [初版 · 松手后](https://ma-jt.github.io/written-in-wind/) | [修改后 · 松手后](https://ma-jt.github.io/written-in-wind/) |
| :--: | :--: |
| [![初版的漩涡消散](showcase/before.jpg)](showcase/before.jpg) | [![修改后的风丝还在回旋](showcase/after.jpg)](showcase/after.jpg) |

在 **00:23.60** 和 **00:41.70**，同一个红点沿着同一条轨迹画完了圈。两次松手相差 18.1 秒，程序只改动了一个数。把 `coast` 从 0 改成 2，漩涡的强度在一秒后减半，两秒后归零。周围的风一直在吹。

[![第二笔卷起的模拟风场，点击进入互动](showcase/wind.webp)](https://ma-jt.github.io/written-in-wind/wind.html)

**[这一笔，换你来画 ↗](https://ma-jt.github.io/written-in-wind/wind.html)**　按住鼠标或用手指拖动，松开后看风怎么走。点击「切换到初版」可以对比同一手势。键盘 R 重播，空格暂停。

## 保存这部短片

| 成品 | 下载 |
| --- | --- |
| 普通话女声版，配乐和风声随讲述起伏 | [1080p MP4 ↓](https://github.com/Ma-Jt/written-in-wind/releases/download/v1.0.0/Written-in-Wind-Mandarin-1080p.mp4) · [简体中文 SRT ↓](https://github.com/Ma-Jt/written-in-wind/releases/download/v1.0.0/Written-in-Wind-zh-Hans.srt) |
| 无旁白原版，保留原始配乐和拟音 | [1080p MP4 ↓](https://github.com/Ma-Jt/written-in-wind/releases/download/v1.0.0/Written-in-Wind-Original-1080p.mp4) |
| 单文件风场，可离线操作 | [HTML ↓](https://github.com/Ma-Jt/written-in-wind/releases/download/v1.0.0/Written-in-Wind.html) |

两版画面相同。全长 54 秒，1920 × 1080，30 帧/秒，H.264 与 AAC 立体声。网页播放使用 720p 版本，切换时保留播放位置。

## 制作手记

[![代码字符组成的曲面和 Codex 标志](showcase/codex.jpg)](https://ma-jt.github.io/written-in-wind/)

我想用一件能亲手试的作品，介绍 [OpenAI](https://openai.com/zh-Hans-CN/about/) 和它开发的编程智能体 [Codex](https://openai.com/zh-Hans-CN/codex/)。从问号里被吹走的一点，到片尾落下的句号，风场由程序模拟。画面来自两版程序的逐帧渲染，代码与测试结果为阅读方便重新排版。测试包括鼠标拖动、浏览器模拟触控、强度衰减、两秒归零和离线重放。

Ma-Jt 独立制作。使用 Codex、Cinetic Studio 与 HyperFrames，配乐和普通话合成旁白由 Sound 生成，风声、纸擦和触控声经程序合成与混音。地球散点采用 [Natural Earth](https://www.naturalearthdata.com/) 的陆地数据。[OpenAI 和 Codex 标识](https://openai.com/brand/)归 OpenAI 所有。本片没有官方出品或背书。

[版本及校验值](https://github.com/Ma-Jt/written-in-wind/releases/tag/v1.0.0)　·　[更多作品与研究](https://ma-jt.github.io/project-catalog/)
