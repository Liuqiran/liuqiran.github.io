---
title: "Anki Audio Player：把你的 Anki 卡片变成个人听力资料库"
translationKey: "anki-audio-player"
slug: "anki-audio-player"
url: "/zh/posts/anki-audio-player/"
author: Qiran
type: post
date: 2026-12-25
lastmod: 2026-12-25
draft: false
ai_assisted: true
tags:
  - Anki
  - 语言学习
  - Android
  - 技术
---

Anki 是一个非常适合利用间隔重复来记忆单词和句子的工具。然而，日常生活中有很多时候，我们不方便看手机屏幕，却完全可以戴上耳机听东西。

于是，我开始开发一个独立的 Android 应用——**Anki Audio Player（Anki 音频播放器）**。它与 AnkiDroid 配合使用，将已有卡片中的音频组织成能够连续、反复播放的队列。

## 为什么开发这个软件？

学习外语时，我常常希望反复听已经学过的单词、例句及其翻译。在散步、通勤或者从事重复性工作时，虽然不方便操作 Anki 卡片，却可以利用这些时间熟悉语言的声音。

与其寻找一套通用听力课程，或者手动导出成千上万个音频文件，为什么不直接听自己已经在 Anki 里学习的内容呢？

这就是 Anki Audio Player 的出发点。多年积累的卡片不仅可以用来复习，也可以成为一个随着学习不断扩充的个人听力资料库。

## 主要功能

- 读取 AnkiDroid 本地牌组。
- 按卡片正面、背面的顺序播放音频，保留卡片中有意设置的重复。
- 多选牌组，在随机播放模式下分别设置抽样权重。
- 支持顺序播放、随机播放，以及按 AnkiDroid 当前复习队列快照播放。
- 可以排除尚未学习的新卡片，设置重复次数和音频间隔。
- 支持后台播放和媒体控制；锁屏表现仍需在不同设备上验证。
- 支持兼容的卡片模板 TTS（文字转语音）指令，使用 Android 可用的语音。
- 在本地保存播放设置。

应用本身没有网络权限，通过 AnkiDroid API 读取卡片，不提交复习答案，也不改变复习历史。系统 TTS 引擎是否联网，则取决于所使用的引擎及语音。

## 一个实际使用场景

以一个虚构的使用场景为例：假设一张西班牙语卡片包含单词、例句以及相应的英文释义和翻译。播放器可以先读西班牙语单词和例句，再读英文内容，然后自动进入下一张卡片。

学习法语、意大利语或其他语言时，也可以采用相同的方式，只要卡片中有兼容的音频或 TTS 指令。这样就能集中听自己学过的内容，而不必不断寻找新的听力资源。

## 听力是补充，而不是替代

主动回忆和间隔重复仍然是我学习过程中重要的一部分。反复听音频不能自动替代主动回忆，也不会推进 Anki 的复习排程。

不过，它可以在日常生活中增加与已学语言接触的机会，尤其是利用那些原本不方便看书或操作手机的时间。

## 重要：AnkiDroid 版本兼容性

**Anki Audio Player 并非独立的记忆卡片软件，必须在同一台 Android 手机上安装兼容版本的 AnkiDroid 才能使用。** 并非所有 AnkiDroid 版本、发行变体或第三方修改版都保证兼容。

- 请使用官方标准包名的 AnkiDroid（`com.ichi2.anki`），确保其对外卡片 API 可用，并授予播放器所需的 AnkiDroid 数据访问权限。不支持不同包名的 Parallel 多开版本。
- 如果需要播放卡片中的原始录音，推荐从 [AnkiDroid 官方 GitHub Releases](https://github.com/ankidroid/Anki-Android/releases) 下载稳定的 **Full / full-universal 完整版**（不要选择 Parallel），并将媒体保存在可访问的共享目录。Google Play 版不一定完全不能用，但 Android 11 及以上限制访问其他应用的 `Android/data` 私有目录，因此可能需要另备一份可访问的 `collection.media` 文件夹。
- 如果牌组仅使用 TTS，通常不必授权媒体文件夹，但仍需要兼容的卡片模板及已安装的 Android 语音引擎和语音。
- 目前尚未通过真机测试确定最低兼容版本及完整兼容性列表。建议选择官方稳定版，并先测试播放器能否读取牌组、播放几张卡片。如果现有版本可以正常使用，无需更换。

**更换或重新安装 AnkiDroid 前，务必完成同步，并备份卡片集合及媒体文件。** 不要仅仅为了排查播放器问题就卸载 AnkiDroid。

## 如何在 Android 手机上下载和安装？

目前软件通过 GitHub Actions 提供测试安装包。截至 2026 年 12 月 25 日，最近可下载安装的测试版本为 **v0.1.5**（12 月 4 日构建）。新版 v0.1.8 源码已成功编译，但永久签名尚未配置，未签名安装包不能直接安装。

**[前往 GitHub 下载 v0.1.5 测试版](https://github.com/Liuqiran/Ankiplayer/actions/runs/47301756788)**

手机操作步骤：

1. 使用手机浏览器打开上面的构建页面。如有提示，登录免费的 GitHub 账号。
2. 向下滑动，找到 **Artifacts（构建产物）**，点击 **AnkiAudioPlayer-debug**，下载 ZIP 压缩包。
3. 用手机自带的文件管理器解压 ZIP，找到其中的 `app-debug.apk`。
4. 点击 APK 安装。Android 可能要求允许浏览器或文件管理器安装未知来源的应用；确认信任文件后再授权，安装完毕可以关闭该权限。
5. 先打开 AnkiDroid，再打开 Anki Audio Player。授权读取 AnkiDroid，选择牌组；如果需要播放原始录音，再授权可访问的媒体文件夹。

也可以打开 [GitHub Actions 页面](https://github.com/Liuqiran/Ankiplayer/actions)，选择成功完成的构建，确认其构建产物是可安装的已签名 APK。不要安装名为 `unsigned-release-not-installable` 的未签名产物。GitHub Actions 的构建产物会过期，上述测试版链接不是永久下载地址。

**注意：** 这是旧的调试签名测试版，并非最新源码版本。其签名可能与之前安装的版本不同。如果 Android 提示无法覆盖安装，请勿为了尝试而随意卸载已有播放器，卸载会清除播放器设置。无需卸载 AnkiDroid 本身。

永久签名配置完成并正式发布后，将优先通过 [GitHub Releases](https://github.com/Liuqiran/Ankiplayer/releases) 提供 APK，届时也可以使用 [Obtainium](https://github.com/ImranR98/Obtainium/releases) 添加仓库地址 `https://github.com/Liuqiran/Ankiplayer` 检查更新。目前 Releases 尚无正式 APK。

软件仍处于早期开发阶段，Android 存储限制、TTS 引擎差异和复杂卡片模板都可能影响播放。本项目独立开发，并非 Anki 或 AnkiDroid 官方产品。

[项目源码](https://github.com/Liuqiran/Ankiplayer) · [反馈问题](https://github.com/Liuqiran/Ankiplayer/issues)

如果你也使用 Anki 学习外语，欢迎试用并反馈不同牌组、语言和 TTS 引擎的使用体验。

我的想法很简单：**让自己无论身处何地，都能更方便地听到已经学过的内容。**
