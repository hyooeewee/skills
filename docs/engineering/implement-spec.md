## 它做什么

`implement-spec` 接收一个 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) 及其 [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket)，在一次运行中将整个工作完成。编排用的 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 把每个 ticket 交给一个在独立 git worktree 中工作的实现者 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，将每个完成的分支合并到单一的 **integration branch**，对结果运行 [code-review](https://aihero.dev/skills-code-review)，并解决这些 tickets。

它将 tickets 作为 **任务图** 而非列表来读取。阻塞边决定什么可以开始，因此在任何时刻都存在一个 **前沿**，由所有阻塞器已落地的 tickets 组成，前沿上的每个 ticket 同时运行。这与逐个处理 tickets 的区别在于：图的形状决定节奏，而非追踪器上 tickets 的顺序。

## 何时使用它

你通过输入 `/implement-spec` 来调用它，agent 不会主动使用它。

| 你的情况                                                                                                                                                     | 选择                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| 一个已拆分为带阻塞边 tickets 的 spec，你想一次运行完成                                                                                                                       | `/implement-spec`                                    |
| 一次一个 ticket，在你自己的 [上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window), [清除](https://www.aihero.dev/ai-coding-dictionary/clearing)之间清除上下文 | [implement](https://aihero.dev/skills-implement)     |
| 尚未拆分为 tickets 的 spec                                                                                                                                     | [to-tickets](https://aihero.dev/skills-to-tickets)优先 |
| 没有真实图结构的小块工作                                                                                                                                             | [implement](https://aihero.dev/skills-implement)直接   |

## 先决条件

* **Issue 追踪器。** 该技能从已配置的追踪器 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 读取 tickets 并在其上解决它们。如果未配置，它会停止并提示你先运行配置，而不是盲目猜测。
* **带阻塞边的 tickets**，如 [to-tickets](https://aihero.dev/skills-to-tickets) 所写。没有边时图是扁平的，所有 tickets 同时开始。
* **一个能在后台运行 subagents 并给每个分配 git worktree 的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)。** 该技能的存在是为了并行运行 tickets，所以在一次只运行一个 subagent 的 harness 上，它只是一个更慢的 `implement`。

## Integration branch

所有工作落地在同一个分支上。每个实现者：

1. 开始前确认其 worktree 基于 integration branch，
2. 用 [tdd](https://aihero.dev/skills-tdd) 构建其 ticket，红-绿一次一个切片，
3. 在报告完成前将 integration branch 的最新提交合并到自己的分支，使落地成为快进合并。

追踪器决定是否存在 pull request。如果你的追踪器通过 PR 关闭工作，或你要求创建 PR，该技能在首次合并后打开一个草稿 PR。结束时它重写 PR 正文，将代码审查报告评论到 PR 并标记为就绪。否则运行停留在 integration branch 上，每个 ticket 按追踪器的方式解决，这在本地 markdown 追踪器上可完全离线工作。

实现者通过 [context pointers](https://www.aihero.dev/ai-coding-dictionary/context-pointer)（spec、ticket、共享探索笔记、早期提交）与编排器对话，而不是粘贴摘要。这保持每个 subagent 的提示词精简，给编排器的窗口留出空间给图结构。

## 常见问题

**这与在每个 ticket 上自己运行 `/implement`有何不同？**

这正是该技能存在的理由。发布前，人们不断自行构建类似工具，一位用户描述需求：他们想要“subagents 实现 tickets”，而不是“当 spec 可能包含 5 个以上 tickets 时，不得不单独创建新会话并逐个告诉它们实现一个 ticket”。使用 `implement` 时你是调度员：每个 ticket 一个 [session](https://www.aihero.dev/ai-coding-dictionary/session)，中间清除上下文，自己跟踪哪些 tickets 已解除阻塞。`implement-spec` 将这项工作交给单个编排会话。代价是你不再在每个 ticket 落地时阅读其工作；你在最后审查 integration branch。开始运行时，清除上下文并输入 `/implement-spec` 并指向 spec（issue 编号或文件路径）。对于没有真实图结构的小改动，跳过它直接用 `implement`。

**它需要 GitHub 吗？我想让它停在分支上。**

不需要了。一位喜欢进行中版本的用户正好有这个抱怨：“它最后会创建 PR，这需要像 GitHub 这样的在线仓库。我希望它能离线完成相同工作并停在合并了所有工作的分支上。”现在运行结束于 integration branch。只有当配置的追踪器通过 PR 关闭工作或你要求创建 PR 时才会打开 PR，因此在本地 markdown 追踪器上，运行结束时所有 tickets 已解决且工作已合并到分支上。

**它的审查和修复循环运行了数小时，或者持续“修复”尚未构建的 tickets。**

这两种情况都发生在 `code-review` 运行在技能指定的唯一时间点之外时。它将代码与整个 spec 对比，所以只有在每个 ticket 都落地后才有意义。如果在运行中途运行，每个未构建的 ticket 都会读作失败。Agent 随后构建该 ticket，触发另一次审查。最后，技能运行一次 `code-review` 并将所有发现发送给一个修复 subagent，但尚未说明修复后何时停止。一位用户报告一个五 ticket 的功能“审查和修复循环耗时约四小时”。如果你看到第二次广泛审查开始，告诉它对修复的发现运行聚焦检查并停止。预期第一次审查会发现真实问题。运行的输出是一个由审查完成的草稿，不是可以直接发布的成品。

**它像 implement 一样驱动 TDD 吗？**

现在是的，最初不是。运行进行中版本的用户注意到“实现者 subagents 没有继承 /tdd 指令”，所以一旦从单 ticket 扩展到整个 spec，红-绿就停止了。现在每个实现者都用 `tdd` 构建其 ticket。仍然没有像 `implement` 会话中那样交互式确认接缝的步骤，所以如果想钉住接缝，请在 spec 或 tickets 中命名它们。

**两个并行运行的实现者在同一文件上冲突，或为同一事物取了不同名字。**

Worktree 不消除冲突；它们将冲突推迟到合并时。从 ticket 文本写出的阻塞边是对每个 ticket 将触及哪些文件的猜测，两个“代码库不同部分”的 tickets 仍可能共享一个消息目录、配置注册表或类型。每个实现者只看到自己的 ticket 和共享笔记，从不看到其他人的进行中工作，所以一位用户的 web 和 mobile tickets 将同一字符串分别加为 `blockedSince` 和 `blockedOn`。当两个前沿 tickets 触及同一文件，要么在它们之间加阻塞边使其顺序运行，要么让探索笔记固定每个 ticket 添加的确切名称。

**阻塞的 tickets 永远不开始，即使其阻塞器已合并。**

这是 GitHub 上的已知问题。追踪器的 blocked-by 计数仅在阻塞器*关闭*时下降，而 tickets 通常在 PR 合并时关闭，那是运行的结束。追踪器是起始图的正确来源，但在运行中途是陈旧的。告诉编排器自行跟踪哪些 tickets 已合并到 integration branch 并据此计算前沿。

**这能替代 Sandcastle 或 AFK 脚本吗？**

不能。人们问是因为技能现在深入实现：“Sandcastle 还相关吗？你们的技能似乎也能处理实现了。”`implement-spec` 在一个 harness 会话内让 agent 负责编排，无需基础设施，且让你能观察和引导。对于真正 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 的工作，确定性循环（[Sandcastle](https://github.com/mattpocock/sandcastle)、shell 脚本、CI 作业）更快、更便宜、更可靠，因为没有 agent 做编排决策。

**一个 ticket 的关键测试在其 worktree 内被跳过，却报告通过。**

工作树仅包含 Git 跟踪的内容。读取 .gitignore 忽略的固件、本地数据库或凭据的测试可能会在那里静默跳过。对于验证依赖未跟踪材料的工单，请告诉编排器在主检出中运行它。

## 如果它起作用了

* 每当图允许时，多个实现者同时运行，而不是一个接一个。
* 工单在其最后一个阻塞项落在集成分支上时立即开始，而不是在整个运行结束时。
* 每个工单的追踪都显示 `tdd` 正在运行，且在代码之前有一个失败的测试。
* 合并到集成分支是快进合并，而不是冲突解决。
* 运行在一个分支上结束，所有工单都已解决，仅当你的追踪器需要时才创建 PR。

## 它在系统中的位置

`implement-spec` 是主链的构建步骤，作为并行替代方案，替代为每个工单运行一次 [implement](https://aihero.dev/skills-implement)：

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)，它声明了作为任务图读取的阻塞边，以及 [code-review](https://aihero.dev/skills-code-review)，它在收尾前在集成分支上运行。[ask-matt](https://aihero.dev/skills-ask-matt) 是在你不确定处于哪个流程时，对整个集合的路由器。
