---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本研讨会中，你让 GitHub Copilot 执行了多项任务，以改善用户体验并添加功能：为代码添加文档、实现供设计团队迭代的相关游戏功能，以及添加高对比度和浅色模式等无障碍功能。现在审查这些更改，必要时向 Copilot 提供反馈。

### 场景

使用生成式 AI 并不会改变软件设计和 DevOps 的基本原则。始终需要审查生成的代码，并遵循常规 DevOps 流程。接下来先审查 Copilot 为代码文档、相关游戏功能和无障碍功能生成的建议，然后再为团队启用审查。

## GitHub Copilot 云智能体与安全性

云智能体会异步且自主地执行任务，因此设有安全限制：

- Copilot 对存储库只有读取权限，只能写入自身任务分支。
- 云智能体在 GitHub Actions 中运行，并使用独立的临时环境。
- 任何 GitHub Actions 工作流都必须经人工批准后才能运行。
- 默认情况下，[外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先通过 GitHub.com 上的标准 PR 界面，查看 Copilot 云智能体创建的第一个 PR（为代码添加文档）。

> [!NOTE]
> PR 中可能会出现 GitHub Copilot 被防火墙阻止的警告。这是预期行为，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如有需要，可以[自定义或禁用云智能体防火墙][agent-firewall]。

1. 在 github.com 上打开存储库并选择 **Pull Requests**。
2. 打开标题类似 **Add missing documentation** 的 PR。
3. 如果 PR 仍带有 **[WIP]** 标记，表示 Copilot 还在处理任务。等待其完成；可能需要几分钟。
4. 选择 **Files changed** 选项卡，检查更改。

   ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新添加的 TSDoc 文档注释及其他文档。具体更改可能不同；留意练习 2 中查看过的 TSDoc 注释、TypeScript 约定和文件注释头。
6. 审查完成后，返回 **Conversation** 选项卡并向下滚动。
7. 如果看到工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流会出现在 PR 的检查区域。等待单个 Astro 应用的项目检查完成并通过，这可能需要几分钟。

## 向 GitHub Copilot 请求更改

可以像与团队成员协作一样，在 PR 评论或代码行内评论中提及 Copilot，让它继续处理反馈。结果具有非确定性，因此不必使用固定提示。可以要求 Copilot：

- 在代码文件顶部添加简要说明文件用途的注释头；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建介绍 Astro 应用结构的 README。

1. 在评论中提及 **@copilot**，并提出其中一项更改或其他文档要求。
2. 选择 **View Session** 观察 Copilot 启动新会话并处理更改。
3. 选择 **Back to pull request** 返回 PR。
4. Copilot 完成后，查看 PR 中的新提交，并在 **Files changed** 选项卡中审查更改。

可以持续迭代，直到对结果满意。之后可将 PR 从草稿改为可审查状态，再合并到 main 分支。

![将 PR 转为可供审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来审查 Copilot 为游戏详情页添加相关游戏功能的 PR。

1. 打开 GitHub 存储库，选择 **Pull Requests**。
2. 打开标题类似 **Show related games on the game details page** 的 PR。
3. 选择 **Files changed**，审查生成的代码。
4. 如果工作流等待批准，返回 **Conversation** 并选择 **Approve and run workflows**。
5. 等待 PR 检查完成并通过。也可以在 Codespace 中手动测试：打开终端，将 `<branch-name>` 替换为 Copilot 创建的分支名（例如 `copilot/fix-8`），然后运行：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能。可以继续通过 **Conversation** 选项卡中的新评论请求调整，例如更改显示的相关游戏数量，或补充注释头和 TSDoc 文档注释（该任务是在更新自定义说明之前分配的）。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的功能。PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 中通过控制中心追加的浅色模式。

1. 在 GitHub 存储库中选择 **Pull Requests**。
2. 打开标题类似 **Add high contrast mode to website** 的 PR。
3. 如果 PR 仍带有 **[WIP]** 标记，请等待 Copilot 完成。
4. 选择 **Files changed**，并重点检查：
   - 用于切换模式的 UI 组件；
   - 用于保存用户偏好的本地存储；
   - 高对比度和浅色模式的 CSS 或样式更改；
   - ARIA 属性、键盘导航等无障碍属性；
   - 管理模式切换的 JavaScript/TypeScript 代码。
5. 审查完成后，在 **Conversation** 选项卡中批准并运行等待批准的工作流，然后等待项目检查通过。
6. 也可以在 Codespace 中检出 Copilot 创建的分支并手动测试。启动应用，在浏览器中检查模式切换，并确认刷新页面后设置仍然有效。

无障碍自定义智能体会引导 Copilot 遵循无障碍最佳实践。如果发现问题，可以像处理其他 PR 一样在评论中提及 **@copilot** 并请求更新。

## 可选练习 — 继续委派任务

云智能体适合处理真实待办事项，让你可以转而处理其他工作。可以在自己的存储库中创建更多议题并分配给 Copilot，例如：

- 在游戏详情页添加支持者兴趣表单；
- 为游戏列表添加分页；
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成云智能体系列练习，并完成了以下工作：

- 查看存储库中的自定义说明文件，了解它们如何影响云智能体生成的结果；
- 将议题分配给 Copilot 云智能体，并观察它设置环境、制定计划和异步执行任务；
- 创建并使用无障碍自定义智能体，添加高对比度和浅色模式切换功能；
- 使用 Copilot 智能体页面监控任务，并在会话运行期间引导它；
- 审查云智能体的 PR，并通过提及 `@copilot` 请求更改、批准工作流。

## 回顾与后续步骤

云智能体系列练习已完成。若要继续探索，可以学习其他系列：

- 🖥️ **[VS Code 系列](../../vscode/)** — 在 IDE 中使用 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 系列](../../cli/)** — 在终端中完成两项经过审查的更改，使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

还可以在自己的存储库中尝试以下内容：

- 将重构或测试覆盖率议题分配给云智能体；
- 为其他领域创建自定义智能体；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
