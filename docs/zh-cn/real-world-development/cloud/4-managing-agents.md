---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot 云智能体处理了三项改进用户体验和添加功能的任务。云智能体虽然可以异步自主工作，但监控任务仍然很重要。

可以通过多种方式管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个控制中心，可以查看所有带有未关闭 PR 的智能体任务、检查执行过程，并引导正在运行的会话。

本课将浏览智能体页面以监控云智能体任务，并引导正在运行的会话添加功能。

## 场景

团队要求添加高对比度模式后，意识到也应该添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，因此希望引导它同时实现这两种模式。

## 查看 Copilot 云智能体任务

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表应包含代码文档、游戏数据 API 和网站高对比度模式等任务。
3. 选择一个正在运行的任务，查看 Copilot 已执行的步骤，例如检出代码、创建工作环境、设置 MCP 服务器，以及完成任务的其他操作。

> [!NOTE]
> 具体步骤会因 Copilot 当前的工作状态和执行方案而异。

4. 查看右侧显示的 PR 面板，其中可以跟进 PR 和更改的文件。

## 引导云智能体

查看当前任务后，在 Copilot 处理高对比度模式时要求它也添加浅色模式。

1. 选择与添加高对比度模式相关的会话。具体标题取决于 Copilot 使用的名称和任务进度。

   ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话显示已完成设置并开始处理任务。
3. 在 **Steer active session while Copilot is working** 对话框中输入：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认提示并将其加入工作流程。

## 让 Copilot 继续工作

Copilot 会更新任务，并在完成当前步骤后将新要求加入工作流程。这个过程需要几分钟，可以利用这段时间回顾已学内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot 云智能体任务的中心。可以跟踪正在运行和已完成的任务、审查执行过程，并重新引导正在运行的任务。

你已使用控制中心监控云智能体，并引导一个正在运行的会话添加功能。接下来，审查 [Copilot 创建的拉取请求并迭代改进][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
