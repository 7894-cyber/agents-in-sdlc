---
title: "第 8 课 - 创建并合并功能 PR"
description: "审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置和测试都保存在同一分支中。现在应一起审查这些更改并创建拉取请求。星级评分 PR 是手动合并的；这一次将使用 **Agent Merge** 管理合并流程。

> [!NOTE]
> 实际上通常会将功能、说明更新、技能更新和 QA 智能体拆分到几个 PR 中。为简化本研讨会，这些工作共用一个对话和分支，并放在同一个 PR 中。

本课将了解 Agent Merge 如何自动处理合并流程、检查完整功能更改和验证证据、创建筛选功能 PR，并在审查后启用 Agent Merge。

## 场景

整个筛选功能工作流都使用 Copilot 规划、实现并验证了功能。Tailspin Toys 现在希望自动处理 PR 的后续工作，同时由开发人员保留合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理合并拉取请求所需的后续工作。启用后，Copilot 会解决 PR 阻塞项，例如修复持续集成（CI）检查失败、处理审查评论，以及在需要时变基；随后在存储库允许的情况下启用 GitHub 自动合并。

此前由你手动选择 **Merge pull request**。Agent Merge 可以代为处理，但启用前仍要先审查工作并确认已准备好合并。

## 使用 Agent Merge 管理 PR

完成代码后，一起审查更改、创建 PR，并让 Agent Merge 处理其余流程。

1. 返回 Codespace。
2. 输入 `/agent` 打开智能体对话框。
3. 从选项中选择 **Default** 并按 <kbd>Enter</kbd>。
4. 输入 `/pr create` 创建新 PR。
5. 输入 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 会监控 PR 的持续集成流程。检查全部成功后，它会执行合并。
7. 确认 Copilot 显示类似“PR #14 was squash-merged successfully.”的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需的批准、分支保护、合并队列、存储库设置或权限要求。如果操作受阻，请查看报告的原因；在存储库允许的情况下，完成人工审查并手动合并。

## 总结与后续步骤

你已自动化开发流程中的多个部分，包括代码生成、测试和验证，以及 PR 流程。具体来说，你了解了 Agent Merge、审查了完整功能更改和验证证据、创建筛选功能 PR，并在审查后启用了 Agent Merge，确认 PR 已合并。

接下来，[探索更多 Copilot CLI 斜杠命令][next-lesson]，管理上下文、模型、共享和可选的云端委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
