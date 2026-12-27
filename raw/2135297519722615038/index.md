---
title: "Post by @zujingpgg on X"
author: "@zujingpgg"
site: "X (Twitter)"
published: 2026-12-22
source: "https://x.com/zujingpgg/status/2135297519722615038"
domain: "x.com"
language: "en"
description: "研究了半天 Pi Roam 的 Mac 客户端，最后我把它装在了一台没有桌面环境的 Ubuntu 服务器上。 Pi Roam 有意思的地方不只是把 Agent 搬到桌面，而是让人、Agent 和其他用户可以直接协作，操作同一套工作界面。 另一个亮点是生成式 UI。可以直接让它"
word_count: 585
---

研究了半天 Pi Roam 的 Mac 客户端，最后我把它装在了一台没有桌面环境的 Ubuntu 服务器上。

Pi Roam 有意思的地方不只是把 Agent 搬到桌面，而是让人、Agent 和其他用户可以直接协作，操作同一套工作界面。

另一个亮点是生成式 UI。可以直接让它按照我们的需求生成各种界面和小应用，而且它自己也能理解这些生成出来的东西，后续想增加功能、调整交互，继续对话就行。

通过源码发现，Pi Roam 没走 Electron 或 Tauri 那套路线，而是采用 Node.js / TypeScript 服务 + React Web 界面，各平台客户端再用原生 WebView 承载界面。  
例如，Mac 用 Swift / SwiftUI + WebKit。

既然服务和界面能分开跑，我干脆让 Ubuntu 常驻服务，其他设备通过 Tailscale 私网访问，再用 Chrome 安装成 PWA。

刚打开时我还嫌它是个毛坯房：眼前只有一个菜单栏和聊天框。

没急着复刻 Armin Ronacher 演示视频里的井字棋，我先做了三个小实验：

1）多人共享 Widget

让 Agent 现场造了一个计数器，第二个人通过分享链接进来后，两边可以实时修改同一个数字。

2）人和 Agent 共画 Board

让 Agent 画了一张架构图，我在上面随手做了些标注，再让它根据我标注继续完善方案。它能直接看懂画板上的内容，不用额外截图解释。

3）人和 Agent 共用终端

手动打开一个终端，让 Agent 直接读取并操作这个已有窗口。

整个过程没有搭前后端、登录系统，也没另起 Web Server。Widget、Board 和 Terminal 都由 Pi Roam 自己托管和提供能力。

当然，现在也还有不少粗糙的地方：  
一开始面对一个空白界面，不知道该让 Agent 干什么。  
单独分享 Widget 的入口不太好找。

折腾一圈，回头再看 Pi Roam 这间 "毛坯房"，我已经开始琢磨怎么把它装修成自己想要的工作空间了。

![](assets/HaIYO-4agAAN3aa.jpg) ![](assets/HaIYPn3bYAARyV_.jpg) ![](assets/HaIYQ-6bkAAwsBE.jpg) ![](assets/HaIYStaasAAD_hX.jpg) ![](assets/HaIYTVDb0AALNMx.jpg)
