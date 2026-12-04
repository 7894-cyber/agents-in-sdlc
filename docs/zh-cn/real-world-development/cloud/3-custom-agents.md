---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 的[自定义智能体][custom-agents-concept]是针对开发工作流中特定任务或领域定制的 AI 助手。可以在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，为其提供聚焦的说明、最佳实践、编码模式和领域知识，帮助它更有效地完成特定类型的工作。团队可以将专业知识编写成可复用的智能体，例如用于检查 [WCAG][wcag] 合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以全局放在 `~/.copilot/agents` 中。每个文件都包含 YAML frontmatter，至少需要 `name` 和 `description` 字段，后续 Markdown 提示则定义智能体的行为、专长和说明。

### 自定义智能体与智能体技能

自定义智能体和[智能体技能][agent-skills-concept]有些相似：两者主要通过 Markdown 文件定义，都会告诉 AI 如何执行任务。可以这样区分：**自定义智能体是执行者，技能是工具**。

自定义智能体有独立的上下文窗口，能够编排技能甚至其他智能体来完成工作。本实验中的无障碍自定义智能体会根据无障碍指南审查并更新网站；它也可以调用 PR 工作流或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方法。和其他 AI 应用一样，应在自己的环境和场景中测试并不断迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

自定义智能体可以帮助你了解智能体的定义方式，以及如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期反馈指出，由于文字和背景的对比度不足，有些用户难以阅读当前的深色主题。设计团队因此要求添加可切换的高对比度模式。

无障碍功能至关重要，因此将使用自定义智能体快速生成此功能。

## 查看无障碍自定义智能体

项目已经提供了无障碍自定义智能体。查看其内容，了解它将如何引导 Copilot：

1. 返回 codespace，打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

3. 浏览后续部分，了解其代码生成职责、无障碍最佳实践、HTML/CSS/JavaScript 示例，以及常见问题。

## 创建并分配议题

GitHub 的智能体页面是集中管理环境中所有智能体的控制中心。可以在这里分配任务、监控任务并引导智能体。现在创建高对比度模式议题并分配给 Copilot：

1. 打开存储库，选择 **Issues** 选项卡。
2. 选择 **New issue**，再选择 **Blank issue**。
3. 将标题设为 `Add high contrast mode to website`。
4. 将说明设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. 选择 **Create** 创建议题。
6. 在右侧选择 **Assign to Copilot**，再从自定义智能体列表中选择 **Accessibility agent**。

   ![云智能体分配界面中突出显示自定义智能体和无障碍智能体](../../../_images/ex5-select-custom-agent.png)

7. 选择 **Assign**。Copilot 会在后台开始处理任务。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 自定义智能体][custom-agents]，也就是针对特定任务和领域定制的 AI 助手。使用自定义智能体可以将团队专长和标准编写成可复用内容，引导 Copilot 更有效地完成工作。

你了解了自定义智能体的定义方式，以及如何将任务分配给智能体。Copilot 正在实现高对比度模式；接下来可在[控制中心监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织使用自定义智能体做准备][org-custom-agents]
- [为企业使用自定义智能体做准备][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
