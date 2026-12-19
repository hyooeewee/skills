# `misc/` 技能的变更

`skills/misc/` 下的技能（`git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises` 以及之后加入的任何内容）均已冻结。针对它们的错误报告、功能请求和 PR 均已关闭。

## 为什么这不在范围内

`misc/` 是我保留但很少使用的技能的去处。它们未被推广：不随 Claude Code 插件发布，没有文档页面，我也不日常运行它们，因此无法判断修复是否正确，也无法察觉何时破坏了其他功能。以与推广技能相同的标准维护它们，成本相当于一个推广技能，但使用量却只有其一小部分。

它们保留在仓库中，不再维护，因为现状下对某些人仍然有用。如果某个技能对你不起作用，请用 skills.sh 安装并修复你的副本：文件归你所有，可随意编辑。

如果某个 `misc/` 技能后来被推广回 `engineering/` 或 `productivity/`，从那时起它就重新纳入维护范围。

## 先前的请求

* \#14: "setup-pre-commit/SKILL.md 中的潜在拼写错误"
* \#301: "`block-dangerous-git.sh` 会被任何 git 全局选项绕过（例如 `git -C <dir> push`)"
* \#465: "git-guardrails-claude-code 文档缺少相较于内置 Claude Code 拒绝规则的优势说明"
* \#898: "git-guardrails-claude-code：缺少 jq 时 hook 会 fail-open，且未覆盖常见 git 拼写"
