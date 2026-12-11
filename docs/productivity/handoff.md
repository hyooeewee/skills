## 它做什么

`handoff` 将你当前所在的对话压缩成一份 **handoff 文档**：一个 markdown 文件，写入你操作系统的临时目录而不是工作区，以便一个新的 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 可以读取它来接手工作。

它给你的是 **可移植性**，而不是压缩，所以这个技能比听起来要窄得多。只有当工作必须 *转移* 时，你才需要一个文件：转移到新的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)、新目录、同事，或你想要分叉出去的副任务。如果没有东西需要转移，你就不需要 handoff。留在 [session](https://www.aihero.dev/ai-coding-dictionary/session) 中，`/clear`、[subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) 和 `/compact` 覆盖了普通的阶段结束情况，而且 `/compact` 比这个技能更常覆盖这种情况。

## 何时使用它

你通过输入 `/handoff` 来调用它；agent 不会主动去用它。传递一条关于下一个 session 用途的备注，技能就会为该目的写入文档。

共有四种触发情况，仅此四种：

| 情况                                                                                                               | 为何需要文件                                                                       |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 交换 harness (Claude → Codex)&#xA;新的 harness 无法看到旧的 \[上下文]\(https\://www\.aihero.dev/ai-coding-dictionary/context) | 新的 harness 无法看到旧的 [上下文](https://www.aihero.dev/ai-coding-dictionary/context) |
| 移动到不同的目录或仓库                                                                                                      | 原型目录是常见情况                                                                    |
| 把工作发送给同事                                                                                                         | 他们需要可以阅读的东西                                                                  |
| 分叉出阶段中途发现的副任务                                                                                                    | 你继续工作；第二个 agent 接手分叉                                                         |

对于其他任何情况（相同 harness、相同目录、你完成了 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 并转入实现），请使用 `/compact`。[ask-matt](https://aihero.dev/skills-ask-matt) 在阶段边界上提供了所有五个选项的有序树。

## 分叉是人们会跳过的用法

这个技能的描述读起来像是会话恢复：写个总结，在这里结束，在那里恢复。按这种理解，它看起来像是一个更差的 `/compact`，所以人们会跳过它。分叉用例才是值得了解的那个。你 **留在自己的 session 中**，把累积的上下文副本交给并行工作的第二个 agent。

这正是通过 [prototype](https://aihero.dev/skills-prototype) 绕道所利用的。你正深陷设计讨论，遇到一个只有跑代码才能定夺的问题，而你不想把建立起来的线索花在探究上。移交给原型 session，拿到答案，再把答案移交回来，从原线程引用它。工作跨越了两次，你的原始对话保持存活，且你无需重复解释。

阶段边界上的五个选项中有三个保留不同的东西：`/compact` 保留你的意图，`/clear` 什么都不保留，`/handoff` 保留工作的可移动性。

## 什么会转移，什么不会

文档承载了活线程（进行中的事、原因、下一步）外加一个 **suggested skills** 部分，列出下一个 agent 应该去用的技能。技能在写入文件前会清除机密信息。

它刻意不携带任何已经写下来的东西。文档通过路径或 URL 引用规格、计划、ADR、issue、提交和 diff，绝不复制它们。这能保持文件体积小，也能让已定的细节只存在于一处，而不是两份会逐渐离心的副本。

## 常见问题

**Handoff 还是 compact？**
`/compact`，除非有东西在转移。停留在同一个任务上是 compact，不是 handoff。当 harness 和目录都不变、你需要留在循环里时，阶段边界树大多数天都止步于 `/compact`。`/handoff` 并不总结得更好。它的优势在于结果是一个文件，你能把它带到 `/compact` 够不到的地方。

**compact、clear 和 handoff 实际有什么区别？**
每一个保留的东西都不同。`/compact` 压缩当前上下文并在新窗口继续，所以你的意图存活。`/clear` 清空窗口从零开始。当身后的一切都可丢弃时这是对的，但如果不是，你无法撤销。`/handoff` 写入一个可移植的文件，所以工作能在移动到别处时存活。这三个都把 **[primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source)**（发生时的对话）变成 **[secondary source](https://www.aihero.dev/ai-coding-dictionary/secondary-source)**（它的摘要）。继续是唯一不这么做的选项，这也是为什么你首先排除它。

**我的 handoff 文件去哪了？**
它去到了临时目录，这是该技能最常被报告的问题。技能将其解析为 `$TMPDIR`，否则为 `/tmp`（Windows 上为 `%TEMP%`），但路径很长。在继续之前，请求返回路径并保存它。临时目录是刻意的，因为 handoff 是一份在途文档，不是你维护的制品。临时目录也不持久，下一个问题会解释。

**我的 handoff 在两个 session 之间消失了。**
某些环境会在 session 间清空临时目录（Codex 是报告案例），重启会清空 `/private/tmp`。如果下一个 session 不在一小时内开始，或在不同 harness 下开始，请在文件写入后尽快自行把它复制到持久位置。文档 *指向* 的任何东西同样适用：如果 dispatch 引用了临时目录下的其他文件，下一个 agent 无法追踪。

**我实际怎么把它交给下一个 agent？**
打开新 session 并指向该路径：读取此文件，然后继续。指向文件，而不是把摘要粘贴进 shell 命令。当你把包含反引号或 `$(...)` 的摘要插值到 `claude "<summary>"` 时，shell 会搞乱它。通常的结果是静默截断而不是报错，所以新 agent 以不完整的简报开始，而没有任何东西告诉你。

**这和 `/branch`、`--fork-session`、或内置的 `/handoff` 一样吗？**
它们相似，不完全相同。`/branch` 不是这里发布的技能；`/handoff` 是规范名称。fork 继承上下文的完全副本；这个技能产生一个 *针对性* 压缩，针对陈述的下一个任务，输出为文件。在 fork 能胜任的地方（同一台机器、同一 harness、同一目录），fork 更省事。当目的地是 fork 够不到的地方时，文件是更好的选择。

**什么时候东西应该放在 `CLAUDE.md` 里？**
问问它下个月还真不真。`CLAUDE.md` 是关于项目的常驻上下文，无论相关与否都会被加载进每个 session。handoff 关乎一件进行中的工作，一旦工作落地就没用了。如果你反复重述某个事实，它属于 `CLAUDE.md`。半完成的任务属于 handoff。

**它捕捉的是 what，不是 why。**
这是公平的批评，常被提出。两件事有帮助。传递参数（告诉它下一个 session 是为了什么），这样技能会保留对 *那件事* 有影响的推理，而不是把它压扁。并留意那些 session 从未验证过的自信断言，例如 "X 没建" 或 "Y 做完了"。文档带有日期，并告诉下一个 agent 在行动前检查分支、PR 和 issue，但以事实形式写下的信念仍可能成为后续一切的虚假前提。移交前阅读文档，把你仅假设的东西降级。

**为什么它是技能而不是斜杠命令？**
两者都行；它们适合不同场景。作为技能，它通过与这里其他东西相同的安装路径发布和更新，这使它可共享。阻止 agent 自发触发它的是它的 frontmatter，而不是机制。

## 如果它起作用了

* 文档只占对话的一小部分，规格、issue 和 diff 以路径和 URL 的形式出现在其中，而不是复制的文本。
* 你可以在没有打开原始 session 的情况下直接阅读它，并知道接下来该做什么。
* 新的 agent 直接开始工作，而不是要求你重新解释设置。
* 在分叉情况下，当你回到原 session 时，它保持不变。
* suggested-skills 部分列出了你自己会去使用的技能。
* 其中没有任何密钥、令牌或密码。

## 它在系统中的位置

`handoff` 是一个 **随时可用的独立技能**。它在 session 之间工作，而不是在构建链内部。它很窄，你用它的频率会比阶段边界上的其他四个选项低。它最近的邻居是 [prototype](https://aihero.dev/skills-prototype)，因为 prototype 住在自己的目录里，而往返的出去再回来正是这个技能所为的移动。当你在边界上不确定是继续、clear、handoff、delegate 还是 compact 时，[ask-matt](https://aihero.dev/skills-ask-matt) 拥有对那五个选项排序的树，并能把你路由到这一组的其余部分。
