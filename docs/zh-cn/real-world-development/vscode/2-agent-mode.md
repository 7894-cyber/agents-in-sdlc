---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是简单的应用更新，通常也要修改多个文件并运行测试。开发人员需要找到相关文件、进行更改、运行测试、调试并反复修正。Copilot 智能体模式可以更自主地处理这些工作：先探索项目结构，再协调更新、运行任务并自动修复发现的问题。

> [!NOTE]
> 智能体模式和云智能体虽然名称相似，但适用于不同场景。智能体模式在 IDE 中工作，可快速反馈并随时交互；云智能体则像团队成员一样异步处理任务，通过议题和拉取请求与你协作。

本练习将了解 Copilot 如何探索项目、确定相关文件、跨 UI 和数据层实现功能，以及如何审查生成的更改和测试。

## 场景

随着游戏列表不断增长，希望用户能按类别和出版商筛选游戏。上一课已添加 publishers helper，现在将使用 Copilot 智能体模式完成数据层、UI 和测试的其余工作。

## 运行 Tailspin Toys 网站

开始更改之前，先查看网站当前功能。Tailspin Toys 是带有开发者主题的棋盘游戏众筹平台，可列出游戏并显示详细信息。它是一个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能由使用标准 DOM API 的小型 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单个 Astro 开发服务器。

1. 返回上一课使用的 codespace；此时应已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开终端。
3. 更新 main 并创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

   Astro 服务器就绪后会显示类似以下内容：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后在终端中选择 `http://localhost:4321`。

> [!NOTE]
> 如果弹出提示，询问是否打开 `http://localhost:4321` 浏览器窗口，请选择 **x** 关闭它。
>
> 在 codespace 中选择终端的 localhost 链接，会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 codespace 网站服务器的私有隧道。

### 浏览网站

网站包含以下主要功能：

- **主页**：显示棋盘游戏的标题、图像和描述。
- **游戏详情页**：选择游戏后查看标题、描述、出版商和类别等详细信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。模式和模型会因练习而异；各步骤会在需要时说明。

项目模板已自动创建一组待办议题。请使用 Copilot 查看这些议题：

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。它可以自主规划并跨文件实现更改、运行终端命令和调用工具。
2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某个模型。编写研讨会时使用了 Claude Sonnet 4.5，因此示例使用该模型，以便建议尽量一致。但大型语言模型具有非确定性，实际建议可能不同，这是正常现象。

> [!NOTE]
> Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许运行列出所有议题的命令。
5. 查看生成的议题列表及 Copilot 提出的优先级。

## 查看说明文件

生成代码前，先查看用于提供上下文的说明文件。本练习将使用介绍网站功能实现方式的 [UI 说明][ui-instructions]。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看其中的架构概览、组件设计、可测试性和无障碍原则，以及指向 Astro、Tailwind CSS 和 Drizzle 说明文件的链接。

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置。这样可以复用指导、拆分复杂说明，并提供示例和模板。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## 实现筛选功能

筛选功能至少涉及三项更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页，添加筛选 UI。

合并前还要确保测试通过。Copilot 智能体模式可以完成这些工作：

1. 继续当前对话，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 说明文件。

   ![选择 UI 说明文件的示例](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍选择 **Agent**。
4. 确认模型仍选择 **Claude Sonnet 4.5**。
5. 发送以下提示，让 Copilot 根据待办议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并找到相关的数据层 helper、UI 和测试文件，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会探索项目、修改文件并运行测试，这可能需要几分钟。过程中编辑器可能会显示 **Keep** 和 **Undo**；等 Copilot 完成后再决定是否保留更改，无需在工作进行时选择。

7. Copilot 提示运行测试时，选择 **Continue**。

   ![Copilot Chat 提示用户确认运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 处理中可能会暂停，甚至出现测试失败。Copilot 会在生成代码和运行测试之间迭代，直到完成任务且不再发现错误。
9. 检查生成的代码是否存在问题。

   ![已完成的 Copilot 智能体模式会话](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> 始终审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站，试用新功能。
11. 确认功能正常且代码审查完成后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 添加功能。你了解了 Copilot 如何跨 UI 和数据层实现功能、探索项目并协调更改，以及如何在合并前审查生成的更改和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，然后为更改创建拉取请求。

### 加分探索练习——实现分页

随着游戏列表增长，网站需要支持分页。使用本练习学到的技能，请 Copilot 更新网站以实现分页。考虑遵循现有最佳实践并使用说明文件、决定是否让用户选择每页条目数，以及在提示中提供实现所需的指导。可以与 Copilot 多次迭代并补充上下文，这是正常的协作流程。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：用途及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
