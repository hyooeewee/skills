---
name: setup-matt-pocock-skills
description: 为工程技能配置此仓库：设置其 issue 跟踪器、分流标签词汇和领域文档布局。在其他工程技能首次使用前运行一次。
disable-model-invocation: true

---

# 设置 Matt Pocock 的技能

搭建工程技能所依赖的每仓库配置：

* Issue tracker：问题存放的位置（默认为 GitHub；本地 Markdown 也开箱即支持）
* Triage labels：用于五个标准分流角色的字符串
* **领域文档**：`GLOSSARY.md` 和 ADR 所在的位置，以及读取它们的消费者规则

这是一个提示驱动的技能，不是确定性脚本。先探索，展示发现，与用户确认，然后写入。

## 流程

### 1. 探索

查看当前仓库以了解其初始状态。读取所有已存在的内容，不要臆测：

* `git remote -v` 和 `.git/config`：这是 GitHub 仓库吗？是哪一个？
* 仓库根目录下的 `AGENTS.md` 和 `CLAUDE.md`：两者是否存在？其中是否已经有 `## Agent skills` 部分？
* 仓库根目录下的 `GLOSSARY.md` 和 `GLOSSARY-MAP.md`，以及遗留的 `CONTEXT.md` / `CONTEXT-MAP.md`。如果遗留文件存在且是领域术语词汇表（而非 `CLAUDE.md` 链接的代理上下文文件），则提议将其 `git mv` 重命名为 `GLOSSARY` 名称，并在 `docs/agents/domain.md` 中重写这些名称。
* `docs/adr/` 以及任何 `src/*/docs/adr/` 目录
* `docs/agents/`：此技能的先前输出是否已经存在？
* `.scratch/`：表明已经使用本地 Markdown issue 跟踪器约定的迹象
* 是否安装了 `triage` 技能？（与此技能并列的 `triage` 技能文件夹，或你的可用技能中的 `triage`。）这决定了 B 部分是否要运行。
* [有界上下文](https://martinfowler.com/bliki/BoundedContext.html)，采用 DDD 的定义。几乎每个仓库只有一个。

### 2. 展示发现并询问

概述现有的内容以及缺失的内容。然后按顺序处理各部分。一次一个部分，一个答案，接着下一个。

每个部分都以推荐答案开头，以便用户能用一个词接受。仅当选择真正存在分支时才给出单行解释；如果探索已确定答案（未安装 `triage` 时的 B 部分、只有一个有界上下文时的 C 部分），则完全跳过该部分。

**部分 A：Issue tracker。**

> 解释器："Issue tracker" 是此仓库问题存放的位置。像 `to-tickets`、`triage` 和 `to-spec` 这样的技能会从中读写。它们需要知道是调用 `gh issue create`、在 `.scratch/` 下写入 markdown 文件，还是遵循你描述的其他工作流。选择你实际上为此仓库跟踪工作的位置。

默认姿态：这些技能是为 GitHub 设计的。如果 `git remote` 指向 GitHub，则推荐 GitHub。如果 `git remote` 指向 GitLab（`gitlab.com` 或自托管主机），则推荐 GitLab。否则（或用户偏好），提供：

* **GitHub**：问题存放在仓库的 GitHub Issues 中（使用 `gh` CLI）
* **GitLab**：问题存放在仓库的 GitLab Issues 中（使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI）
* **Local markdown**：问题作为文件存放在此仓库的 `.scratch/<feature>/` 下（适合单人项目或没有远程仓库的仓库）
* **Other** (Jira, Linear 等)：请用户用一段话描述工作流；技能将把它记录为自由文本

将选择记录在 `docs/agents/issue-tracker.md` 中。GitHub 和 GitLab 模板带有一个“PRs as a request surface”标志，默认**关闭**。保持关闭：想要在分流队列中包含外部 PR 的用户稍后可在文件中翻转该标志。

GitHub 或 GitLab 跟踪器需要一个可访问的仓库。当用户选择其中一个但没有 `git remote` 指向该主机时，先从用户处获取仓库 URL 并配置好（如需 `git init`，则 `git init`，再 `git remote add origin <url>`），然后再继续。当在该目录下 `gh repo view` / `glab repo view` 能打印出项目信息时即视为完成；若无法打印，则停止并告知用户缺少什么。

部分 B：Triage label vocabulary。如果未安装 `triage` 技能（探索已告诉你），则完全跳过此部分，因为未安装的技能不需要标签。

如果已安装，只问一个问题：

> 你想保留默认的分流标签吗？（推荐：**是**）

默认值是五个标准角色，每个标签字符串等于其名称：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。在 **yes** 时，按原样写入它们。只有当用户说“不”时（通常是因为他们的跟踪器已经使用了其他名称，例如 `needs-triage` 对应 `bug:triage`），才收集覆盖项，以便 `triage` 应用现有标签而不是创建重复项。

**C 部分：领域文档。** 默认为**单上下文**（仓库根目录下一个 `GLOSSARY.md` + `docs/adr/`）。这适合几乎所有仓库；直接写入，无需询问。

仅当探索发现多个有界上下文时，才提供**多上下文**（根目录 `GLOSSARY-MAP.md` 指向各上下文的 `GLOSSARY.md` 文件）。然后确认他们想要哪种布局。

### 3. 确认并编辑

向用户展示草稿：

* 要添加到正在编辑的 `CLAUDE.md` / `AGENTS.md` 中的 `## Agent skills` 块（选择规则见第 4 步）
* `docs/agents/issue-tracker.md`、`docs/agents/domain.md` 和 `docs/agents/triage-labels.md` 的内容（最后一项仅在安装了 `triage` 时）

让他们在写入前进行编辑。

### 4. 写入

**选择要编辑的文件：**

* 如果 `CLAUDE.md` 存在，则编辑它。
* 否则如果 `AGENTS.md` 存在，则编辑它。
* 如果都不存在，请用户选择创建哪一个；不要替他们选择。

当 `CLAUDE.md` 已经存在时（反之亦然），永远不要创建 `AGENTS.md`；始终编辑已存在的那个。

如果所选文件中已有 `## Agent skills` 块，则就地更新其内容，而不是附加重复块。不要覆盖用户对周围部分的编辑。

该块：

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

在 GitLab 上，将 `### Issue tracker` 摘要以以下内容结尾："Write merge request (MR) descriptions with the `pr` skill."

仅在 `triage` 已安装且 B 部分运行时，才包含 `### Triage labels` 子块并写入 `docs/agents/triage-labels.md`。否则两者都省略。

当 B 部分在 GitHub 或 GitLab 上运行时，为跟踪器中缺少的每个已配置标签创建标签（`gh label create` / `glab label create`）。

然后使用此技能文件夹中的种子模板作为起点写入文档文件：

* [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
* [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
* [issue-tracker-local.md](./issue-tracker-local.md): 本地 Markdown issue 跟踪器
* [triage-labels.md](./triage-labels.md): 标签映射（仅当安装了 `triage` 时）
* [domain.md](./domain.md): 领域文档消费规则 + 布局

对于“其他”issue 跟踪器，请根据用户的描述从头编写 `docs/agents/issue-tracker.md`。

### 5. 完成

告诉用户设置已完成。提及他们稍后可直接编辑 `docs/agents/*.md`；仅当他们想切换 issue 跟踪器或从头重来时才需要重新运行此技能。
