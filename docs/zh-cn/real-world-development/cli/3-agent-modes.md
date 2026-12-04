---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确定方案、使用 Autopilot 根据议题构建筛选功能，并在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

刚刚为项目添加了一个小功能，但更大的更改需要更完善的流程。GitHub Copilot CLI 可以融入组织现有的开发流程，帮助团队以正确方式构建正确功能。本课开始一系列智能体驱动的开发练习：从议题开始实现功能、确保代码有效并按预期运行，最后成功合并。

> [!NOTE]
> 后续功能练习会继续使用同一对话和分支。实际工作中，通常会按文件类型使用不同分支或 PR；此处为聚焦核心概念而简化流程。

本课将从 GitHub 议题启动新对话、在 Plan 模式中明确需求、使用 Autopilot 实现功能、审查代码，并在转发的浏览器中手动验证功能。

## 场景

Tailspin Toys 的游戏目录不断增长，访问者需要按类别和出版商筛选游戏。待办议题描述了功能，但组合筛选等细节需要在编码前确定。你将使用 Plan 模式确定这些选择，然后批准 Autopilot 执行范围明确的实现。

## 背景

将 AI 编码智能体引入开发流程，并不会改变软件开发的基本原则。常见开发流程包括：

1. 从描述需求的议题开始。
2. 制定构建方案。
3. 编写并审查代码。
4. 运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码审查完成且持续集成通过后，合并代码。

> [!NOTE]
> 具体流程因团队和组织而异，但大多数流程都与上述步骤类似。

遵循标准流程可以确保 AI 生成的代码满足需求，并像人工编写的代码一样经过审查。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可在模式之间切换：

- **Interactive**：你与智能体协作；智能体提出更改并等待你的输入后再继续。
- **Plan**：智能体先创建计划，在计划阶段不能编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并迭代，直至完成任务。

先使用 Plan 模式审查方案，然后使用 Autopilot 实现。

## 从议题开始

1. 返回 Codespace。如果它已停止，请先重新启动。
2. 确认星级评分 PR 已合并。
3. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
4. 更新 `main` 并创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 连按两次 <kbd>Tab</kbd> 打开 **Issues** 选项卡。
7. 按 <kbd>A</kbd> 显示所有议题。
8. 使用方向键选中 **Allow users to filter games by category and publisher** 议题。
9. 按 <kbd>C</kbd> 将议题加入提示并返回 **Session** 选项卡。

提示中会出现 `#7` 或类似编号。`#` 可将 GitHub 议题或拉取请求添加到上下文中。

## 规划筛选功能

规划可以在实现功能或执行任务前明确方案。对于复杂任务，花时间规划通常很有帮助。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan 模式，确认提示下方显示 **Plan**。
2. 在刚添加的议题引用后输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会先探索项目，再确定实现方案。过程中可能会询问筛选行为的细节，请根据自己的偏好回答。

3. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
4. 浏览计划，并要求 Copilot 修改不符合决定的部分。

## 批准 Autopilot

计划审查完成后，使用 Autopilot 实现：

1. 选择 **Accept plan and build on autopilot (recommended)**，或当前版本中含义相同的选项。
2. 确认提示下方显示 **Autopilot**。
3. 观察 Copilot 如何按照计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准计划后可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再判断检查是否完成。

## 审查并验证实现

代码生成后，像审查其他代码一样，在合并前审查它并运行网站。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Interactive 模式，确认提示下方不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`，检查筛选功能实现和测试。
3. 根据议题和规划阶段做出的决定审查结果。
4. 审查完成后，按 <kbd>Esc</kbd> 退出差异视图。
5. 查看项目检查结果，并要求 Copilot 修复失败项。

## 探索新功能

请 Copilot 启动应用，并通过 Codespaces 转发端口打开网站：

1. 发送以下提示：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别、出版商筛选以及规划中决定的组合方式。
4. 确认重置和无结果状态符合议题及规划中的约定。
5. 返回 Codespace，请 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

本课使用不同对话模式构建并审查了功能：从 GitHub 议题启动 Copilot 对话、在 Plan 模式中明确需求、使用 Autopilot 实现、审查代码，并在转发浏览器中手动验证。

接下来，使用[自定义说明][next-lesson]深入了解代码生成方式，确保代码遵循已记录的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
