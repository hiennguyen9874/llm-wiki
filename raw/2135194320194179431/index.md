---
title: "Pi 官方做了一个 Agentic OS "
author: "@chasen_liao"
site: "X (Twitter)"
published: 2026-12-22
source: "https://x.com/chasen_liao/status/2135194320194179431"
domain: "x.com"
language: "en"
description: "昨天晚上刷到 Pi Roam 这东西，看到里面 Chord 这套架构有点意思，挺好奇的，所以做了一篇全流程拆解 接下来从一个实际场景出发，顺着整体架构往下理，讲清楚它到底是怎么跑起来的，以及对做 Agent"
word_count: 5240
---

![Cover image](assets/HaG5lM7aoAATY0P.jpg)

昨天晚上刷到 Pi Roam 这东西，看到里面 Chord 这套架构有点意思，挺好奇的，所以做了一篇全流程拆解

接下来从一个实际场景出发，顺着整体架构往下理，讲清楚它到底是怎么跑起来的，以及对做 Agent 的人来说，哪些设计值得参考

先看一个场景

假设你在 Mac 上跑了一套 Pi Roam，项目代码放在一台通过 SSH 接入的 Linux 机器上

你在浏览器里开了两个会话，A 负责检查代码，B 在跑另一项任务

给 A 发这么一句话

在远程项目目录里开一个交互式终端，跑 npm run dev，保持服务运行，再起三个子 Agent 分别检查入口代码、依赖配置和测试用例

等终端开始刷日志，你把电脑上的标签页关了，过一会儿用手机连回同一套 Pi，点开刚才的终端，还能接着看输出

再往前走一步，假如中间连 Mac 上的 Pi Server 都重启了一次呢？

只要远端机器上的 pi-env 和它托管的程序一直活着，Pi Server 启动以后还能重新接上这个终端

但这时候有个更麻烦的问题

**假如终端已经开好了，Agent 还没收到工具返回值，进程就挂了，恢复以后会不会再跑一次 npm run dev？**

要回答这个问题，得先看清楚它的整体架构

整体架构

按 Pi Roam 内置的本地 Runner 来看，一次远程任务会涉及四个位置

![](assets/HaG2iWwaQAAgCmo.jpg)

- **浏览器**：展示界面，实时看终端列表和输出
- **Pi Server（Mac 上常驻）**：接入浏览器、管理工作空间和共享对象，再按需启动每个会话的 Session Worker
- **Session Worker（按会话启动）**：跑 Agent 循环、请求模型、执行工具逻辑，拿到结果再决定下一步
- **远端 pi-env（Linux 机器）与模型 Provider**：远程工作目录里真正启动 shell 和开发服务的是 pi-env，云端模型推理在 Provider 那边完成

回到开头的例子，假设 A、B 两个会话都在工作，B 里只有一个主 Agent

A 的主 Agent 和三个子 Agent 都在 Worker A 里，B 的主 Agent 在 Worker B 里，合起来是五个 Agent、两个 Session Worker，外加 Pi Server 和终端里启动的服务

想在主机上直接核对进程，可以跑

```bash
pi-roam status
```

它会列出 Server 的 PID 和 Session Worker，往 A 里加子 Agent 时可以顺便观察 Worker 列表的变化

所以处理「在远程机器上跑代码」这种请求时，至少得分开看三件事：**Agent 进程在哪、命令在哪执行、模型能看到哪些上下文**

Pi Roam 的 README 里单独列了两个底层库，正好把这几层串起来

- **Chord** 负责跨进程通信：浏览器、Server 和 Worker 之间怎么找对象、调方法、同步状态
- **Durable** 负责任务恢复：Agent 一轮任务走到了哪一步，进程重启以后哪些工作能接着跑

Chord：跨进程对象与状态同步

浏览器、Server 和 Worker 是三个独立进程，Chord 把跨进程共享的能力抽象成远程对象

举个具体的例子：Agent 开了终端，网页侧栏要跟着多出一行

如果手写这套通信，通常得写开终端接口和查列表接口，还得自己处理通知刷新、手机中途接入时的初始状态，以及断线重连后漏掉的变更

在 Pi Roam 的终端面板里，直接是这么一行

```ts
const hold = useHeld(Terminals, { session }, PANE_READ)
```

等 hold.kind 变成 ready，页面就能读 [hold.held.data](https://x.com/chasen_liao/status/hold.held.data).terminals.rows

代码里没写请求地址，Chord 靠对象契约定位对象所在的宿主

## 对象契约

打开 plugins/terminals/own.ts，摘出 Terminals 的前半段

```ts
export const Terminals = terminalsPlugin.remote("terminals", {
  version: 1,
  params: { session: SessionId },
  hostAddress: () => Server(),
  admission: obj({}),
  state: {
    terminals: listOf(TerminalRow),
    screens: listOf(TerminalScreen),
  },
  // 省略方法声明
})
```

这几行定清了三件事

Terminals 是对象类型，{ session } 选定具体会话，hostAddress 指向承载它的 Host，这里就是 Server

浏览器只需要声明自己要看哪个会话的终端，Chord 会按契约找到宿主

参数、状态和方法的输入输出都有 Schema，调用跨过进程边界时还能做运行时校验

再往同一个文件下面翻，能看到另一个对象 TerminalTools

它也按 session 取实例，也在 Server 上，偏偏它的状态是这么写的

```ts
state: {}
```
![](assets/HaG2iW7aUAApPU7.jpg)

浏览器得一直知道列表里有哪些终端、当前屏幕是什么状态，所以面板持有 Terminals，观察自己需要的字段

Agent 开终端、发按键、读输出，走的是 TerminalTools 上的 open、send、read 等方法，用到的时候再拿结果

两套对象的服务端实现最后都会找到同一个 TerminalHost，由它管理这套 Pi 的终端

**人和 Agent 看到同一个终端，连各自调用的对象类型都可以不一样**

## 引用与远程调用

顺着 plugins/terminals/tools.ts 往下看，把参数处理先收起来，开终端的调用可以简写成这样

```ts
const tools = await ctx.get(TerminalTools, { session })
const result = await tools.open({ key, location, command }, ctx)
```

第一行拿到的是一个 Reference 引用，await 成功时对象已经可用，这次绑定需要的状态也都有了初值

第二行写法像调用本地方法，但 open 的实现其实跑在 Server 上

![](assets/HaG2iW7a0AA9zwR.jpg)

Server 收到请求后依次检查权限、找到会话使用的机器、让那边的 pi-env 开终端并登记下来

登记完成以后，浏览器和 Worker 等的并不是同一个结果

浏览器观察 Terminals 的状态变化，此时就能在侧栏看到新终端；Worker 还在等这次工具调用返回，比如等输出里出现某段启动提示

所以「终端创建成功」和「Agent 收到工具结果」是两个不同的时间点，开头那个崩溃问题就卡在这两步之间

## 生命周期：get、hold 与 release

工具和页面对引用的等待方式不同，所以用了两个 API

- **get（给工具用）**：等引用准备好才返回，下一行直接调方法，拿不到就走失败处理
- **hold（给界面用）**：立刻返回引用，方便界面先画出加载中、暂时断线或没权限的状态，再持续观察后续变化；前面的 useHeld 就是 Pi Roam 给页面用的封装

消费端会维护一份状态副本，页面读到的是这份副本的当前值，服务端状态变了再同步更新

用完调用 release() 结束引用和观察，最后一份引用释放后，普通远程对象可以结束，配置了 linger 的对象会短暂保留

真正容易混的是下面三件事的生命周期

![](assets/HaG2jAXbcAAVaGm.png)

你把手机和电脑上的页面都关了，远端服务照样可能继续跑

## 状态与持久化

Chord 把对象内的状态和后台逻辑拆成三类

- **Document**：需要落盘的 JSON 数据，在事务里更新并提交到 Chord 存储
- **Derive**：根据现有状态算出的值（比如当前调用者能不能访问会话），依赖变化时重新计算
- **Job**：跟着对象走的后台工作，发起它的方法返回后继续跑，但跨进程崩溃恢复要另外看持久化机制

具体到终端插件，store.ts 把需要落盘和不需要落盘的数据分得很开

存下来的是每个会话有哪些终端，以及 Agent 发起操作时的调用键；屏幕标题、尺寸和持续刷新的输出都没有写进这份存储

既然实时输出没落盘，Server 重启后的终端画面从哪回来，放到后面的「终端重连与故障恢复」里展开

## 权限与会话隔离

权限隔离分两层，先看 **Chord 的调用者隔离**

假设 Worker B 知道 A 的 session ID，把 ctx.get 参数换成 A，想给 A 的终端发命令，过不了 tools-object.ts 里的 admitOwnWorker

```ts
if (principal.kind !== "worker" || principal.session !== session)
  return constant(NOT_ITS_WORKER)
```

Principal 是调用者身份，跨进程时由连接一侧确定，改请求参数不会把 B 变成 A

Chord 区分远程对象实例时，除了类型和参数，还会算进来自调用者身份的 principal key，所以两个调用者请求同一种对象、传相同参数，也可能绑定到不同实例

再看 **Pi Roam 叠加的权限模型**

全局、项目、会话这类能放东西的地方叫 **Place**，放在里面的机器配置、工具开关等具体对象叫 **Thing**；人或一组 Agent 被分配角色，具体的 Thing 再声明该角色能拿到哪些权限，源码里叫 **tick**

落到终端插件上，校验顺序是这样的

- **Agent 调用**：同一会话的主 Agent 和子 Agent 在角色系统里算同一方，工具清单可各自收窄；通过身份检查后，服务端还要再核对 Agent 对目标机器有没有 Work 权限，开新终端时也会确认会话里确实有对话在这台机器上工作
- **人操作终端**：只有 Read 权限可以看终端，有 Use 权限才能敲命令；哪怕客户端硬发按键，服务端也会丢掉只读用户的输入

插件机制：Facet 与 Registry

前面追一次 open，涉及的 terminals-pane.tsx、tools.ts、tools-object.ts、host.ts 都在 plugins/terminals/ 下，运行时却分布在网页、Server 和 Worker 三个进程里

![](assets/HaG2iW9a0AA7-AS.jpg)

Chord 用 **Facet** 把同一个插件在不同 Host 上的代码拆开，翻看 web.tsx、server.ts、worker.ts，三个入口各自调了 defineFacet

- **网页 Facet**：把终端面板挂到会话侧栏，注册命令和工具卡片
- **Worker Facet**：从运行时拿到会话信息和 Harness，按开关把终端工具提供给 Agent
- **Server Facet**：看 server.ts 里挨着的五行调用，从上往下分别对应存储、终端管理、页面用的对象、Agent 用的对象、实时连接入口
```ts
serveStore(host)
serveHost(host)
serveTerminals(host)
serveTerminalTools(host)
serveAttach(host)
```

各 Facet 提供的能力会登记到 **Registry** 里，需要使用的宿主再从 Registry 读取

这样 Coding 应用不用提前知道有几个侧栏面板，Harness 也不用硬编码导入所有工具插件

插件可以只实现自己需要的部分，比如官方计数器脚手架只写网页和服务端 Facet，页面上多一个按钮，Agent 的工具列表不会跟着变

改完插件跑 pi-roam apply，变更会分发到对应的 Host（包括运行中的 Worker），遇到需要重启底座的改动，命令会单独列出来

至于更新终端插件时正在跑的开发服务为什么不受影响，靠的还是把程序留给远端 pi-env 托管

Worker、Harness 与子 Agent

这一层分三块看：Worker 的启停、Harness 装配对话，以及子 Agent 的归属

**Worker 按需启停**

项目里哪怕留着几十个历史会话，也不用常驻几十个进程

本地 Runner 只有会话需要用到 Worker 时才 fork 进程；这版代码里，等引用、调用、Job、暂留对象都清空且没有其他工作占用，持续空闲 5 分钟后 Worker 会自行退出

所以关掉标签页有没有影响，取决于这个会话还有没有别的工作在跑

![](assets/HaG2iWzbUAA442V.jpg)

**Harness 装配对话**

回到会话 A，Worker 启动后由 plugins/harness/ 负责跑里面的对话

模型和工作目录来自会话里的 Agent 配置；指令、Skills、工具和 hooks 还要看这个会话里生效的 Thing，以及各插件向 Harness 提供的能力

终端工具的命名空间叫 pi\_\_terminals\_\_tools，默认开启 Code Mode 时，模型先看到命名空间和简短说明，需要具体签名再查

```js
return await api("pi__terminals__tools")
```

假设启动脚本就绪时会打印 ready in，Agent 在 Code Mode 里可以这样调

```js
const dev = await tools.pi__terminals__tools__open({
  name: "dev",
  command: "npm run dev",
  match: "ready in"
})
return dev
```

这里有两个容易忽略的细节：一是 match 只决定本次工具调用等到哪行输出就返回，开发服务本身会继续跑，后续还能用 read 看日志；二是这里刻意用了交互式终端，普通一次性命令通常走 bash，不能把终端插件的保活机制套到所有 shell 命令上

**子 Agent 与跨会话通信**

主 Agent 分派任务给三个子 Agent 时，每个子 Agent 都有自己的 Conversation，可以单独选模型、工作目录和工具，主 Agent 能发消息、等回复、停止或归档它们

但这三个子 Agent 全都归 Worker A 管，进程挂了，四段对话的执行都会受影响

如果想找会话 B 的主 Agent 核对结果，要走 agent-to-agent 插件，能不能发起联系取决于两个会话所在的 Agent 网络、收件箱设置和权限

Durable：任务持久化与崩溃恢复

回到开头卡住的地方：npm run dev 已经在远端启动，Server 记下了终端 ID，Worker 还在等 ready in，这时 Worker 崩了

只看对话记录里的「我去启动开发服务」，没法判断远端到底跑没跑起来

[@earendil](https://x.com/earendil)\-works/pi-durable 就是用来管这层执行进度的

它把从收到输入到给出最终回答的过程叫作一次 **Run**，里面包含多个 **Task**

```text
用户输入
  └─ pi.generation    模型决定调用工具
       └─ pi.tool     打开终端，等待输出
            ↓         提交工具结果
     pi.generation    模型拿到结果，继续处理
            ↓
         最终回答
```

pi.generation 和 pi.tool 各自有状态机，每走一步保存检查点

对话里看到的消息和工具结果属于已经发生的记录；调度器还要靠这些检查点知道哪个任务没完成、在等谁、下一步能做什么

崩在不同 Task 上，处理方式不一样：崩在 pi.generation 时，这次请求会被记为失败，后续按重试策略处理；崩在 pi.tool 就更麻烦，因为远端的副作用可能已经发生了

## 工具重放与防重复执行

Durable 会在执行工具前先记下调用意图，进程在执行中崩溃，只有声明了 replay: "safe" 的工具才会在恢复时重新执行，其他工具会给模型一个 interrupted 错误和已提交的部分输出

翻到终端插件的 tools.ts，open 还真写了 replay: "safe"

再往下看几行，传给 Server 的参数里有这么一个字段

```ts
key: callKey(api.taskId)
```

点进 callKey，整个函数就这么长

```ts
function callKey(task: TaskId): string {
  return String(task)
}
```

同一个工具任务重放，task ID 不变，Server 拿到的 key 也就不变

![](assets/HaG2iW3aIAAPsgz.jpg)

在 tools-object.ts 里，host.once(session, key, ...) 负责开终端，等这一步完成再调用 readAfter 等待和读取输出

这里把 **「开一次终端」和「等一次输出」拆成两步**，恢复时按故障范围分三种情况处理

- **只崩了 Worker，Server 还在**：同一个 key 的开终端操作没做完，重放的调用就等第一次做完；已经存好结果，就直接拿原终端 ID 调 readAfter 读输出，不会再开一个 shell 重跑命令
- **Server 中间也重启了**：host.ts 会识别「存储里记录已开始、但查不到完成结果且原执行 Host 已消失」的状态，直接拒绝重做，提示调用方用 list 或 read 确认现场
- **模型看到报错后重新调了一次 open**：这算新工具任务，task ID 变了，旧的 key 也就管不住了

所以看到 replay: "safe"，真正决定安全边界的是工具实现：它拿什么认出上一次调用，以及结果不确定时怎么处理

终端重连与故障恢复

现在回到开头，你在手机上点开刚才那个终端

![](assets/HaG2i_MagAAO9DD.jpg)

页面先通过 Chord 拿到 Terminals 的引用，读出会话里有哪些终端，选中一个终端 ID，再调用 attach

Server 检查权限，给这次连接返回一个一次性地址，浏览器拿它建立一条专门传终端数据的 WebSocket

看 attach-socket.ts，每次新连接建立，Server 都会先发一份屏幕快照，随后再传增量输出，有输入权限的人还可以把按键发回去

所以手机半路连进来，也能直接看到当前屏幕

前面提到 store.ts 没存实时输出，那 Server 重启以后屏幕快照从哪来？

答案在 plugins/terminals/host.ts 开头

- **Server 重启后**：找出存过的终端记录，重连工作机，从偏移量 0 把工作机仍保留的输出重新喂给新的无界面终端，重建屏幕
- **运行中 SSH 短暂断开、原 Host 还在**：从上次收到的位置尝试续接

因此恢复出来的是当前终端画面，不能据此推断从启动到现在的全部日志都永久保存了

最后把开头这个场景拆开，看看具体断在哪

![](assets/HaG2jAdaAAA1Qmt.jpg)

还有一个操作得单独拎出来，**归档或移除会话会终止它的终端程序**，跟关掉浏览器差别很大

所以真遇到 Agent 卡在「正在启动开发服务」，我会先打开终端列表，看看原来的窗口里有没有启动日志、服务有没有占住端口，再决定要不要让它重跑

毕竟 Worker 没等到的那句 ready in，可能早就打在远端终端里了

对做 Agent 的人有什么值得参考

- **把进程、状态和执行环境拆开**

Pi Roam 没有把浏览器连接、Agent 循环和长驻服务绑在同一个生命周期里，Server 管共享对象，Worker 按会话启停（空闲 5 分钟退出），真正跑命令的进程留给 pi-env 托管，这样关掉页面或更新插件时，不会把远端托管的服务一起带停

- **给人和 Agent 暴露不同的对象视角**

Terminals 带状态，方便界面持续观察；TerminalTools 是无状态的，给 Agent 调方法，两边底层共用同一个 TerminalHost，比让界面和工具硬挤同一套接口清楚得多

- **划清「必须落盘」和「按需重建」的边界**

store.ts 只存终端清单和调用键，不存持续刷新的输出；运行中断线从上次位置续接，Server 重启则用工作机仍保留的输出重建屏幕，不用把大量实时输出塞进存储，恢复边界也很明确

- **权限隔离绑在连接身份上，不信任调用参数**

Chord 靠连接一侧确定的 Principal 和 principal key 隔开不同调用者，改参数没法越权；Pi Roam 再叠加 Place、Thing 和角色 tick 做细粒度校验，连只读用户的输入都会在服务端直接丢掉

- **工具想标 replay: "safe"，先做幂等和两段式拆分**

终端插件用稳定的 callKey(api.taskId) 配合 host.once，把「开终端」和「等输出」拆成两步；真遇到 Server 也重启、结果不确定时，宁可拒绝重做并提示用 list 或 read 确认现场，也不盲目重跑有副作用的命令

## 源码阅读路线

按本机 Pi Roam 运行时快照 ee5a7742 整理，开头是用于追踪调用链的假设场景，以下路径相对 [@earendil](https://x.com/earendil)\-works/

- **进程和生命周期** pi-roam/README.md、pi-roam/plugins/runner/README.md
- **对象、引用与权限** chord/README.md、chord/docs/design.md，搜 principalKey、host.hold、hydrated，再对照 pi-roam/docs/target-api.md 的角色与 tick
- **插件与会话** pi-roam/docs/writing-plugins.md 和 pi-roam/plugins/ 下的 harness、subagents、agent-to-agent 各自的 README
- **终端调用**　从 pi-roam/plugins/terminals/ 的 own.ts 看契约，沿 tools.ts → tools-object.ts → host.ts 跟一次 open，搜 callKey、once、readAfter
- **恢复与重连**　对照 pi-durable/README.md 的 Persist and Resume 和工具重放规则，再看终端插件里的 store.ts、attach-socket.ts 和 host.ts

Chasen
