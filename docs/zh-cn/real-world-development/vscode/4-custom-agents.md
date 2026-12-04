---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 的[自定义智能体][custom-agents-concept]是针对开发工作流中特定任务或领域定制的 AI 助手。通过在存储库 `.github/agents` 文件夹中创建 Markdown 文件，可以为智能体提供聚焦的说明、最佳实践、编码模式和领域知识，帮助其有效处理特定工作。团队可以将专长编写成可复用的智能体，例如检查 [WCAG][wcag] 合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以全局放在 `~/.copilot/agents` 中。每个文件都包含 YAML frontmatter，至少需要 `name` 和 `description` 字段；后续 Markdown 提示定义智能体的行为、专长和说明。

### 自定义智能体与智能体技能

自定义智能体和[智能体技能][agent-skills-concept]都有些相似：两者主要通过 Markdown 文件定义，并告诉 AI 如何执行任务。可以这样区分：**自定义智能体是执行者，技能是工具**。

自定义智能体有独立的上下文窗口，可以在工作中编排技能甚至其他智能体。本实验中的无障碍自定义智能体会根据无障碍指南审查和更新网站；它也可以调用 PR 工作流或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方法。应在自己的环境和场景中测试并不断迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期反馈指出，由于文字和背景的对比度不足，有些用户难以阅读当前的深色主题。设计团队因此要求添加可切换的高对比度模式。

本练习将查看现有无障碍自定义智能体，并在 Copilot Chat 中使用它实现高对比度模式。

## 查看无障碍自定义智能体

项目已经提供了无障碍自定义智能体。先从 main 分支创建独立的无障碍功能分支，以便与练习 3 中的筛选功能 PR 分开：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

3. 浏览其职责、网站无障碍最佳实践、HTML/CSS/JavaScript 示例，以及常见问题。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 视图底部的智能体下拉列表中显示 `.github/agents` 中定义的自定义智能体。选择自定义智能体后，该会话会遵循相应的说明和工具配置。

> [!TIP]
> **打开 Copilot Chat**
>
> 返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。模式和模型会因练习而异；各步骤会在需要时说明。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**（若尚未选中）。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部显示当前智能体名称的下拉列表（默认是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat 会探索代码库、提出更改并编辑项目文件。每项编辑都会以内联方式显示文件路径和差异，供你审查。
6. 随着编辑进行，**Files changed** 指示器会更新，显示智能体修改的文件。

> [!NOTE]
> 这个过程可能需要几分钟。Copilot 会修改 Astro 组件、CSS 和相关测试等项目文件。

下一课将审查并引导这项正在进行的工作。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 自定义智能体][custom-agents]，也就是针对特定任务和领域定制的 AI 助手。自定义智能体可以将团队专长和标准编写成可复用内容，引导 Copilot 更有效地完成工作。

你查看了自定义智能体的定义方式，并在 Copilot Chat 智能体模式中使用它。接下来，[监控并引导智能体的工作][next-lesson]，审查实时更改，并在同一会话中添加浅色模式切换功能。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [Awesome Copilot 上的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
