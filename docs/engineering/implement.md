## 它做什么

`implement` 负责落实已经决定好的工作。你把它指向一个[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)、一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，或你在对话中刚商定的计划，它就会编写代码，在接缝处驱动 [tdd](https://aihero.dev/skills-tdd)，边做边做类型检查，最后运行 [code-review](https://aihero.dev/skills-code-review)，并提交到当前分支。

它绝不重新打开计划。没有面谈，没有澄清回合，也没有提出不同方法的建议。上游已定夺的内容即为输入，该技能的全部工作就是将其转化为一次提交。这正是它与在全新的 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 面前输入「构建这个」的区别所在，后者往往在构建过程中重新设计工作。

## 何时使用它

你需要亲自输入 `/implement` 来调用它，代理不会主动使用它。它带有 `disable-model-invocation: true` 设置，因此其他技能也无法调用它。凡是 [ask-matt](https://aihero.dev/skills-ask-matt) 或 [to-tickets](https://aihero.dev/skills-to-tickets) 说「然后对每个工单 `/implement`」，那都是对你的指示，而不是代理会自动做的事。

工作目前所处的位置决定了是否该选用这个技能：

| 工作目前是…                     | 选择                                                                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 跟踪器上的一个工单                  | `/implement #42`，一个工单对应一个 [会话](https://www.aihero.dev/ai-coding-dictionary/session), [清除](https://www.aihero.dev/ai-coding-dictionary/clearing)工单之间的上下文 |
| 一份尚未拆分的规格，并且构建会跨越多个会话      | [to-tickets](https://aihero.dev/skills-to-tickets)先做，然后 `/implement`按工单                                                                                 |
| 一份规格，而且构建规模很小              | `/implement`直接针对该规格                                                                                                                                     |
| 只存在于你刚才的对话中，而且规模还很小        | `/implement`就在那里，在同一个窗口中                                                                                                                                |
| 还没有写在任何地方                  | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，或 [grill-me](https://aihero.dev/skills-grill-me)如果没有代码库                                    |
| 一个具体的、你想以测试优先方式实现的行为，且没有规格 | [tdd](https://aihero.dev/skills-tdd)直接                                                                                                                  |
| 已经构建完成，而你想要检查它             | [code-review](https://aihero.dev/skills-code-review)直接                                                                                                  |

同一会话的情况值得单独说明，因为技能自身的第一行描述并未涵盖它。`SKILL.md` 写着「规格或工单」，这会促使 [model](https://www.aihero.dev/ai-coding-dictionary/model) 去寻找一个不存在的文件。如果计划只存在于对话线程中，调用时要说明这一点。

## 先决条件

`implement` 会提交到你当前所在的分支。它不会创建分支，也不会询问。开始之前，请确认你已位于想要开展工作的分支上。

如果工单来自 [to-tickets](https://aihero.dev/skills-to-tickets)，则 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置了它们所在的跟踪器。`code-review` 读取相同的配置，以便在结束时找到源规格。

## 单次运行会做什么

一次运行包含五个步骤，按顺序：

1. 读取工单及其规格（如果有），并确定接缝。
2. 在预先商定的接缝处驱动 [tdd](https://aihero.dev/skills-tdd)，一次一个红-绿切片。
3. 经常进行类型检查，并在过程中运行单个测试文件。
4. 在最后运行一次完整的测试套件。
5. 运行 [code-review](https://aihero.dev/skills-code-review)，然后提交到当前分支。

一次运行覆盖一个工单。[to-tickets](https://aihero.dev/skills-to-tickets) 生成的工单是示踪垂直切片，大小适合单个全新的 [context window](https://www.aihero.dev/ai-coding-dictionary/context-window)，因此预期的节奏是：清除上下文，实现一个工单，提交，再次清除。每次运行只需要其工单和规格，所以你可以丢弃前一个工单的上下文。

## 预先商定的接缝

该技能的核心思想是**接缝**，即你在不深入内部的情况下观察行为的公共边界。测试位于接缝处。当接缝在任何代码存在之前就已商定，测试就能经久耐用，你可以在不更改测试的情况下重写底层实现。

「预先商定」这部分很重要，也是该技能最薄弱的环节。`implement` 内部没有任何机制来商定接缝。`tdd` 才是负责询问的技能，它拒绝在未确认的接缝处编写测试。因此实际上，商定要么发生在上游的规格中，要么发生在运行的第一次交互中。如果哪里都没发生，运行就变成了「只是写代码」，且没有任何警告。在规格中命名接缝才能防止这种情况。

## 常见问题

**它完成了，但我的工单仍然打开，验收标准仍未勾选。**

正确，也是预期行为。`implement` 没有完成步骤。它在提交处结束，从不触及工作项。GitHub Issues 和本地 markdown 跟踪器都是如此，所以这不是跟踪器集成问题。它也不会根据 `code-review` 的发现采取行动，不会在源工单上勾选 `- [ ]` 复选框。请自行关闭工单并核对标准。这在依赖链上最为重要，因为 `to-tickets` 将前沿定义为所有阻塞者都已关闭的工单。如果没有东西被关闭，就永远不会有东西明显地变为解除阻塞。

**我能让它一次处理我所有的工单，或者并行运行多个吗？**

`/implement` 做不到：一次调用，一个工单。若想在一次运行中完成整个规格，请使用 [implement-spec](https://aihero.dev/skills-implement-spec)，它会将前沿就绪的每个工单交给各自 worktree 中的一个 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，然后将结果合并到一个集成分支上。在一个检出中并行运行多个 `/implement` 会话比不支持更糟糕。有实地报告描述：在一个下午内跨三个问题，一个会话的 `git commit --amend` 落到了另一个会话的提交上，一个 stash 从 `refs/stash` 消失，提交落在了错误的分支上。这些会话共享一个工作目录、一个索引和一个 HEAD。用户用 git worktrees 规避此问题，但 `refs/stash` 在 worktrees 间也是共享的，所以仅用 worktrees 无法解决 stash 问题。

**它能创建一个拉取请求来代替提交吗？**

内置没有此功能。它直接提交到当前分支。许多人觉得这太激进，因为代码落地前他们无法验证是否工作。没有配置标志，也没有 PR 模式。人们在调用时覆盖它（"提交到分支并打开 PR"）或通过编辑技能的本地副本来绕过。当代理确实编写 PR 时，[pr](https://aihero.dev/skills-pr) 会塑造其正文。

**我能把审查排除在运行之外吗？**

可以。有些人不想要它，因为代理审查自己刚写的代码会偏向自己的方案。在全新会话中针对固定点运行 [code-review](https://aihero.dev/skills-code-review) 是一个有效的替代方案。同一个偏见也是为什么该技能在单独的子代理中运行其两个维度的原因。

**一个工单烧掉了 150k tokens。是我用错了吗？**

很可能不是。工单更可能太大了。一次运行要做代码库探索、每个接缝一个红-绿循环、一次完整套件、一次审查，所以非平凡工单超过 100k [tokens](https://www.aihero.dev/ai-coding-dictionary/token) 是正常现象，而非出故障的信号。修复在上游。在 [to-tickets](https://aihero.dev/skills-to-tickets) 中把工单切到合适大小，使每个都装得下一个全新窗口。如果单个工单持续超标，请拆分它，而不是提高 [effort](https://www.aihero.dev/ai-coding-dictionary/effort) 级别。

**`/implement #2`在一个全新会话中处理了完全无关的事情。**

代理在上下文中把 `#2` 解析到了另一个编号列表（如待办文件或清单），而不是配置的跟踪器。`implement` 现在会从问题跟踪器获取传入的引用（及其规格，如果有），在开始前陈述工单标题，并在引用模糊时询问。请核对该标题是否与你意指的工单一致；传入问题 URL 或 `owner/repo#2` 可完全消除歧义。

## 如果它起作用了

* 会话开始时先阅读工单或规格说明，并重述将要构建的内容，而不是问你构建什么。
* 你可以在追踪中看到实际的 `tdd` Skill 工具调用，而不仅仅是测试出现在 diff 中。
* 类型检查和单个测试文件在运行过程中会反复执行，而完整测试套件在接近尾声时运行一次。
* 运行会在当前分支上达到一次提交，而无需你提示它继续。
* diff 是一个工单量的变更：贯穿每一层的垂直切片，而不是几个工单混在一起。

## 它在系统中的位置

`implement` 是主链的构建步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它的邻居有 [to-tickets](https://aihero.dev/skills-to-tickets)，它负责生成 `implement` 所消费的工单，并声明决定其顺序的阻塞边；[tdd](https://aihero.dev/skills-tdd)，它在每个接缝处内部驱动；以及 [code-review](https://aihero.dev/skills-code-review)，它在提交前运行。它位于规划技能的下游，并信任它们。它不会重新验证交给它的内容形态，因此一个结构糟糕的地图或一个水平分层的工单会按原样被构建。

这种信任就是为什么 [wayfinder](https://aihero.dev/skills-wayfinder) 在 [to-spec](https://aihero.dev/skills-to-spec) 处汇入链路，而不是将其地图直接环入 `implement`。仅当工作量评估很小的时候，才直接从地图跳到 `implement`。

[ask-matt](https://aihero.dev/skills-ask-matt) 是你不确定自己处于哪个流程时，对整个流程集合的路由器。
