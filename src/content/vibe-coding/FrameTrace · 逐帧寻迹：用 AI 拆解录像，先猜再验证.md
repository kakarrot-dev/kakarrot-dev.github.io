---
title: "FrameTrace · 逐帧寻迹：用 AI 拆解录像，先猜再验证"
slug: "frametrace"
shortTitle: "FrameTrace"
description: "我给抖音栏目“万物皆可推演”做的 Codex Skill。从一段录像里挑出值得倒回去看的细节，对着原声逐帧核对，再剪成观众能跟着猜的短视频。"
summary: "从录像里找线索，做一期能跟着猜的短视频。"
publishedAt: 2026-12-21
topics:
  - "Agent Skills"
  - "内容创作"
  - "Vibe Coding"
cover: "/images/vibe-coding/frametrace/cover.webp"
logo: "/images/vibe-coding/frametrace/logo.svg"
featured: false
draft: false
---

一颗骰子落在桌上，弹起来又落下，可能响好几声。我把“只听声音，能数出几颗？”做成了 FrameTrace 的示例。上图是这道题的双封面工作台，改好标题和插画，点“打包导出 3:4 + 4:3”，就能拿到横竖两张封面。

## 先找第一声响

我在 Codex 里附上原片，输入 `$ai-deconstruct`，先让它查一个细节。

> 第一声响的时候，骰子碰到桌面了吗？标出这两个时间点，把触桌前后几帧拼起来给我看。

本地取帧脚本用 FFmpeg 导出原尺寸画面，把每张图在原片里的时间记进 `frames.csv`。我可以翻回前一帧，看骰子和桌面之间还有没有缝，再对照同一份录像的音轨。这里要找的是刚开始响的那一刻，最响的地方可能还在后面。

## 剪之前，把关键帧排在一起

我会从提问、原速播放、标注回放和揭晓这几段里各挑一张图，按播放顺序拼起来看。字幕有没有挡住骰子？观众还没听完，画面里是不是已经能数出有几颗了？

下面这张拼图只用了示例的片头和片尾。第一张是开场，后两张取自同一段片尾，能看出邀请观众出题的那句话是怎么分两次出现的。

![分镜拼图，开场用喇叭提示听原声，片尾先出现“想看 AI”，随后补全问题并弹出“评论区告诉我”](/images/vibe-coding/frametrace/storyboard.webp)

拼图一次能排 1 到 12 张。声音还得单独听，尤其是让观众自己数的那几秒，旁白和配乐都得停下来。

## 当前状态

FrameTrace 目前是私有项目。取帧和分镜拼图已经能在本地运行。摇骰子的示例工程可以导出两张 JPG 封面、3.2 秒的竖屏片头和 5.6 秒的竖屏片尾。

示例里没有掷骰子的实拍录像和同期声。中间的盲听和回放要用自己的素材另剪，换题后也要重新录开场那句话。

[GitHub 私有仓库](https://github.com/kakarrot-dev/frametrace) · [阅读复盘《让人听声猜骰子，我却在封面上画了两颗》](/writing/frametrace-dice/)
