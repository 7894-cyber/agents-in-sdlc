---
title: "第 5 课 - 自定义并使用 quality-checks 技能"
description: "查看现有 quality-checks 技能，自定义报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码之外，还有许多工作要做。之前已手动验证代码，并使用说明文件确保代码符合标准；现在还要考虑测试、lint 和持续集成（CI）的其他部分。

**智能体技能**非常适合这类任务！技能可以帮助 Copilot 了解如何正确执行这些操作。

本课将查看现有的 `quality-checks` 技能、自定义结果报告格式，并重新加载和运行该技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能运行单元测试、lint 和类型检查。团队希望改进报告，让结果更容易阅读。

## 说明、脚本和资源

智能体技能将可复用的任务说明、可执行脚本和支持资源打包在一起，由智能体按需加载。技能文件夹的核心是 Markdown 文件 `SKILL.md`，其中的 frontmatter 包含技能名称和描述，后续内容说明技能用途以及何时调用。文件夹也可以包含供技能使用的脚本和其他资源。

> [!NOTE]
> 技能不一定需要额外文件或子文件夹。Tailspin Toys 的 `quality-checks` 技能只包含 `SKILL.md`，因为它使用项目已有命令。

技能可以放在项目 `.github/skills` 文件夹中，作为团队共享和复用的存储库资源；也可以放在用户技能目录 `~/.copilot/skills` 中。

## 探索技能

现在查看 Tailspin Toys 团队用于运行单元测试、lint 和类型检查的 `quality-checks` 技能。

1. 返回 Codespace，在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 查看顶部的 `name` 和 `description`。描述可帮助 Copilot 判断何时调用技能。
3. 阅读说明，留意它如何引导 Copilot 执行测试和 lint。
4. 注意技能目前尚无 **Results output formatting** 部分。

## 更改前运行技能

技能可通过 Copilot CLI 命令或自然语言直接调用。先请 Copilot 运行该技能中的三项检查：

1. 返回筛选功能的 Interactive 模式对话。
2. 发送以下提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 查看最终报告。

## 自定义报告

需要一份更实用的报告，说明运行了什么、是否成功，以及工具实际报告的结果。

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

Copilot CLI 无需重启对话即可重新加载编辑后的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用之前的相同提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 查看最终报告，并与第一次的报告比较。

## 总结与后续步骤

你已自定义并使用现有智能体技能：查看了用于单元测试、lint 和类型检查的 `quality-checks` 技能，改进了结果格式，并重新加载和运行技能。这项更改会与筛选功能一起进入功能 PR。

接下来，让 Copilot 通过 [Playwright MCP 服务器][next-lesson]直接与网站交互。

## 更多技能示例

以下社区示例仅供参考，并非额外任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表及其导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
