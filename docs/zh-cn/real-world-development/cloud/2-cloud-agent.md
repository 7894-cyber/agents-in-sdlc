---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：自定义说明][previous-lesson]

许多组织都面临技术债务，例如未解决的安全问题、需要更新的旧代码，或长期搁置的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成任务后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务交给智能体处理，让开发人员专注于更重要的工作。

本练习将探索如何自定义代码生成环境、确保操作安全、编写范围明确的议题，以及将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。承包团队最初编写的网站缺少代码文档，因此首先需要为应用中导出的函数添加 TSDoc 文档注释。

设计团队还希望改善游戏发现体验：在每个游戏详情页显示同类别的其他游戏，方便用户继续浏览。当前不需要完善的实现，只需要能用于验收测试的体验原型。这个需求目前受阻，优先级低于其他议题。

这类任务很适合交给云智能体异步处理。开发人员可以继续做其他工作，之后再回来审查结果。

## 了解 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，工作方式类似开发人员。可以[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求、设置环境并开始工作。你可以在工作进行期间或完成后查看会话；方案准备好供审查时，Copilot 会在拉取请求中通知你。

## 议题范围要明确

GitHub Copilot 并非魔法，使用它并不能跳过思考。即使看似简单的任务也可能有复杂之处，因此请仔细[界定云智能体任务范围][cloud-agent-best-practices]。将它视为 AI 结对编程助手：分阶段工作、学习、试验并调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明及其作用。分配任务前，先只读查看存储库中的说明文件，留意它们如何影响后续生成的工作：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：查看 `applyTo` frontmatter，它将说明限定到 `**/*.test.ts` 文件。

下一节将把 `Code lacks documentation` 议题分配给云智能体。之后审查 PR 时，留意 TSDoc 注释、TypeScript 约定和文件注释头；这些要求来自上述说明文件。

## 设置云智能体的开发环境

代码任务通常需要特定环境和设置脚本。Copilot 也需要类似开发人员的工作环境。云智能体使用 [GitHub Actions][github-actions] 执行任务，可以通过 `.github/workflows/copilot-setup-steps.yml` 中的[专用设置工作流][setup-workflow]预先安装工具和依赖项。本实验已配置该工作流，确保 Copilot 能使用 Node.js、项目依赖、端到端测试所需的浏览器，以及已迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为这些步骤所需的最低级别。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现为 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该工作流包含一个名为 `copilot-setup-steps` 的作业，会在 Copilot 开始处理 PR 前运行。`workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动测试工作流。

## 添加代码文档

先将代码文档议题交给云智能体，之后再审查它生成的工作。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡，再选择 **New issue**。
3. 选择 **Blank issue**。
4. 将标题设为 `Code lacks documentation`。
5. 将说明设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. 选择 **Create** 创建议题，然后在右侧选择 **Assign to Copilot**，再选择 **Assign**。
7. 打开 **Pull Requests** 选项卡，找到标题类似 `[WIP]: Code lacks documentation` 的新 PR。若暂未显示，稍等片刻并刷新页面。
8. 等待几分钟，直到 Copilot 在 PR 中创建待办列表。Copilot 正在创建环境、运行前面介绍的工作流、分析项目并确定处理方案，因此列表可能不会立即显示。
9. 查看待办任务和 PR 时间线，确认 Copilot 已开始处理议题。
10. 选择 **View session** 查看实时会话。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!NOTE]
> 待办列表可能需要几分钟才会出现在 PR 中。Copilot 需要先创建环境（运行前面介绍的工作流）、分析项目并确定处理方案。

> [!CAUTION]
> 如果状态指示器尚未更新，可能需要刷新页面。

11. 在会话中查看 Copilot 如何探索代码、了解项目状态、制定方案并编写代码。

这可能需要几分钟。云智能体的主要优势之一是能异步处理任务，让你专注于其他工作。接下来会再分配一个任务，然后继续其他工作。

## 在游戏详情页添加相关游戏

1. 返回 github.com 上的存储库，选择 **Issues** 选项卡，再选择 **New issue** 和 **Blank issue**。
2. 将标题设为 `Show related games on the game details page`。
3. 将说明设为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. 创建议题，然后在右侧选择 **Assign to Copilot** 并选择 **Assign**。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

看到议题首条评论旁出现 👀 后，就表示 Copilot 已开始处理。

![Copilot 使用 eyes 表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在后台处理第二个请求。云智能体的工作方式类似软件工程师，因此无需持续监控；完成后再审查即可。接下来了解如何创建和使用自定义智能体。

## 总结与后续步骤

本课介绍了[GitHub Copilot 云智能体][copilot-agents]。可以将议题分配给 Copilot，让它异步处理技术债务、实现新功能，或协助迁移代码框架。

你了解了如何自定义代码生成环境、确保操作安全、编写范围明确的议题，并将议题分配给 Copilot。现在可以继续学习创建和使用自定义智能体。云智能体也支持 [MCP 服务器][cloud-agent-mcp]及前面练习中配置的自定义说明。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
