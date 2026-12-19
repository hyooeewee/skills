# 标准安装块

一个安装说明，一套措辞。`README.md`、`.changeset/*` 以及 `docs/` 下的每个页面都必须只使用**这一套**说法，而不是其他任何内容。先在这里修改，再传播到各处。

## 托管安装优先

优先推荐能自动更新的安装方式。仅针对没有此类安装方式的代理，才回退到 skills.sh 并标记为"手动更新"。仅当路线无需用户运行命令即可更新时，才称其为托管路线。将任何一次性选择加入选项放在其安装命令旁边。永远不要承诺"即时"。

Claude Code 从其官方市场 `claude-plugins-official` 安装。其他所有托管路线均从此仓库自己的市场安装，即 `.claude-plugin/marketplace.json` 和 `plugin.json`。这些路线仅当 `plugin.json` 中的 `version` 发生变化时才会重新安装。发布工作流运行 `npm run version`，该命令将 `package.json` 中的该字段复制过来，因此当"chore: version skills" PR 合并时，用户即可获得新版本。

| 代理          | 路线                               | 自动更新？                                      |
| ----------- | -------------------------------- | ------------------------------------------ |
| Claude Code | `@claude-plugins-official`       | 是，默认                                       |
| Codex       | `@mattpocock`市场                  | 是，启动时，默认                                   |
| Copilot CLI | `@mattpocock`市场                  | 是，一次性 `autoUpdate: true`                   |
| VS Code     | Chat: Install Plugin From Source | 是，每天，默认                                    |
| Gemini CLI  | `gemini skills install`（复制）      | 否。Gemini 扩展需要扁平的 `skills/<name>/`布局        |
| 其他所有        | skills.sh                        | 否。运行 `npx skills update`，并重新运行 `add`以获取新技能 |

来源 (2026-10-08)：Codex `core-plugins/src/manager.rs`；Copilot [cli-config-dir-reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference)；VS Code `pluginAutoUpdate.ts`；Gemini `skillLoader.ts`。

没有人针对本仓库运行过 Auggie、Droid、Qwen 或 Goose，因此它们暂时保留在 skills.sh 上，直到有人测试。

## Claude Code

<canonical-block name="claude-code">

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</canonical-block>

## Codex

<canonical-block name="codex">

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</canonical-block>

## GitHub Copilot (CLI 和 VS Code)

请使用市场安装，而非 `copilot plugin install mattpocock/skills`。Copilot 已弃用直接仓库安装，且无法自动更新。`extraKnownMarketplaces` 条目遵循文档模式，但尚无人运行过。

<canonical-block name="copilot">

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，一次性将以下内容添加到 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中，运行 **Chat: Install Plugin From Source** 并输入 `https://github.com/mattpocock/skills`。它会每天更新。

</canonical-block>

## Gemini CLI

Gemini 不读取 `.claude-plugin`，且 `--path` 只接受一个桶。每个推广桶对应一次安装，恰好得到推广集合（27 个技能，2026-10-07 验证）。

<canonical-block name="gemini">

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</canonical-block>

## 所有其他代理，或可编辑文件 (skills.sh)

`-a` 预选代理。注释中的每个代理均于 2026-10-07 测试过。优先使用 skills.sh 而非代理自带的仓库安装器（如 `amp skill add` 或 `pi install git:…`），因为后者也会拉取 `misc/` 和 `in-progress/`。`npx skills update` 会跳过 `add` 之后上游新增的技能，因此该块提示用户重新运行 `add`。

<canonical-block name="other-agents">

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装程序询问要获取哪些技能时，请包含 `setup-matt-pocock-skills`。要更新，请运行 `npx skills@latest update`，然后重新运行 `add` 以获取新技能。

</canonical-block>

在单独提及某个技能时，请使用单技能形式。`docs/` 页面不使用此块，因为 ai-hero 会在页面正文上方渲染安装组件。请参阅 [writing-docs.md](./writing-docs.md)。

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

```bash
npx skills@latest update <name>
```

</canonical-block>

`skills@latest` 是所有地方固定使用的拼写。

## 两种途径互斥

该插件是一个您订阅的托管、只读捆绑包。skills.sh 会写入您拥有并编辑的文件。同时安装两者会让用户拥有所有技能的两份副本：始终说“选一个”。
