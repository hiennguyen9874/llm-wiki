---
title: "Post by @xiaomovps on X"
author: "@xiaomovps"
site: "X (Twitter)"
published: 2026-12-23
source: "https://x.com/xiaomovps/status/2135538716898914393"
domain: "x.com"
language: "en"
description: "Pi Roam 技术路线拆解，一套反着大厂走的本地 Agent 底座 很久没激情去分析一个Agent了，刚刚好 Pi Roma发布，看了源码和架构之后，分析出的4 个核心选型： 1、前后端解耦，Node.js 和 TS 服务端跑本机，浏览器和桌面薄壳只管渲染，Pi Durab"
word_count: 396
---

Pi Roam 技术路线拆解，一套反着大厂走的本地 Agent 底座

很久没激情去分析一个Agent了，刚刚好 Pi Roma发布，看了源码和架构之后，分析出的4 个核心选型：

1、前后端解耦，Node.js 和 TS 服务端跑本机，浏览器和桌面薄壳只管渲染，Pi Durable 给每个会话独立起约 55 MiB 的 worker，单任务崩了也不会拖死服务还能续跑

2、底层自研 Chord 统一内存、IPC 和 WebSocket 同步，用 Places 管层级配置，Things 管文档、凭据和主机，人和 Agent 共用 5 级权限在提交层卡死

3、上层 TS 拼插件，工具、模型、iframe 小组件和界面都能让 Agent 现场改，底层 Shell 和 SSH 执行交给 Rust 守护进程 pi-env

4、商业化分开，本地开源免费自托管，自己配反代也能公网连，图省心远程漫游和推理再买官方 Radius

不过目前 Alpha 还没补齐 OS 级沙盒，Agent 跑终端拿的是宿主完整权限，官方自己都建议放虚拟机、Docker 或备用机试，不要拿主力机直接开跑

后续等待官方把系统沙盒补齐，其实这条本地优先的路子很有个人 AI 操作系统的味道

唯一吐槽的就是UI真的还需要继续打磨，不过好处就是可以让AI直接开干，不需要等待官方适配

仓库：[https://t.co/nNmGcw18gi](https://t.co/nNmGcw18gi)

![](assets/HaL1IybaQAAu-i_.jpg) ![](assets/HaL1IyfagAAgFck.jpg)
